# VoltOps: project review and interview prep

A review of the code as it stands on `main` (Dec 2026), not of the plan in CLAUDE.md. Where the two differ, this doc says so.

---

## 1. The 30-second pitch

> VoltOps is a self-hosted dashboard for Tesla Solar and Powerwall owners. A background worker pulls energy data from the Tesla Fleet API and weather from Open-Meteo into SQLite. The web app turns that history into one page: live power flow, today's cost by time-of-use period, a 48-hour forecast, equipment health, and a nightly recommendation for the Powerwall backup reserve, with the math shown. It runs in Docker on a home server. It never writes to the battery, and no data leaves the owner's machine.

The interesting engineering is in four places:

1. **Working inside a paid API budget.** Tesla bills per request. The worker meters every billable call in the database and stops the history backfill before the monthly cap.
2. **Time zones and DST.** Every "day" is a site-local day that can be 23, 24 or 25 hours long, and the code handles that everywhere.
3. **A pure core.** I/O happens in one loader; every calculation (forecast, advice, cost, health) is a pure function over plain data, which makes it easy to test.
4. **Explainable advice.** The reserve recommendation is a simple, inspectable formula, and the UI shows its inputs.

---

## 2. Stack, and why each piece

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript (strict), Node 22, pnpm | One language across UI, server, worker. Strict mode plus zod at boundaries. |
| Web | Next.js 15 App Router, React 19, server components | `/home` is a server component that reads SQLite directly. No client data fetching for the main page. |
| UI | Tailwind 4, shadcn/ui (Radix), Recharts | Accessible primitives; Recharts for the timeline and 7-day bars. |
| DB | SQLite (WAL) + Drizzle ORM + better-sqlite3 | Zero config, one file, runs on a Raspberry Pi. WAL lets the web process read while the worker writes. |
| Background | Separate Node process, bundled with esbuild | Polling never runs in the web process; a slow Tesla call can't block a page render. |
| Auth | argon2id password + HMAC-signed cookie | Single admin. No user tables, no sign-up. |
| Crypto | AES-256-GCM for the Tesla refresh token | Authenticated encryption; key from `VOLTOPS_SECRET_KEY`. |
| Validation | zod | Env vars, Tesla responses, Open-Meteo responses, tariff JSON. |
| Tests | Vitest (41 test files), `node --test` for scripts | No test hits the network; adapters test against recorded fixtures. |
| Packaging | Docker Compose: `web` + `worker`, one shared volume | Multi-stage build, Next.js standalone output. |

**Vestigial:** the project started from create-t3-app, so tRPC and React Query are installed and wired, but `appRouter` is empty. Nothing uses them. If asked, say so: it's a deletion candidate.

**Netlify:** `netlify.toml` publishes only `public/`. Its job is to serve the Tesla public key at `/.well-known/appspecific/com.tesla.3p.public-key.pem`, which Tesla requires for partner registration. The app itself does not run there; it's a long-lived Node server plus a SQLite file, which serverless hosting can't run.

---

## 3. Architecture and runtime flow

```
 Tesla Fleet API ──┐                                   ┌── Browser (LAN)
 (owner's own app) │                                   │
                   ▼                                   │
             ┌──────────┐   writes   ┌───────────┐ reads ┌──────────┐
 Open-Meteo ─▶  worker  │──────────▶ │  SQLite   │──────▶│   web    │
 (no key)    │ (Node)   │            │ WAL, one  │       │ Next.js  │
             └──────────┘            │ volume    │       └──────────┘
                                     └───────────┘            │
                                                              └─▶ Tesla live_status
                                                                  (page load, 60 s cache)
```

### Process 1: the worker (`src/worker/main.ts`)

A `setInterval` fires `tick()` every 60 seconds. A `busy` flag drops a tick if the previous one is still running, so ticks never overlap.

| Job | When | What it does | Tesla requests |
|---|---|---|---|
| `runSiteSync` | Once per 24 h (inside a Tesla tick) | `site_info` → upsert `sites`, `tariff_schedule`, log firmware/battery-count changes to `site_events` | 1 per site |
| `syncEnergy` | Hourly, at ≥ 2 min past the hour | `calendar_history` for today, plus any of the last 7 days that are not complete | 1 normally |
| `takeSample` | Hourly, same tick | `live_status` → one row in `samples` | 1 |
| `syncWeather` | Every 3 h | Open-Meteo forecast → `weather_observed` (past hours) + `weather_forecast` (future hours, stamped with `issued_at`) | 0 |
| `fillWeatherGaps` | Every 3 h | Finds days with energy but missing weather; fills recent ones from the forecast API (`past_days`), older ones from the archive API in one request | 0 |
| `backfillStep` ×10 | Every tick | Walks a cursor backwards from 8 days ago to the install date, one `calendar_history` day per step, until the monthly budget is used | up to 10 per minute |

Why 2 minutes past the hour: Tesla needs a moment to finalize the last 5-minute intervals of the hour.

Every job runs inside `guarded()`, which catches and logs `job site=<internal id> ErrorName: message` and never logs tokens, response bodies or Tesla site IDs. One failing site or job doesn't stop the others.

### Process 2: the web app

- `(protected)/layout.tsx` calls `requireAdmin()`: no admin row → `/setup`; no valid session → `/login`.
- `/home/page.tsx` (server component, `force-dynamic`) builds a **Dashboard snapshot** per request:

```
loadSnapshot (I/O: SQL reads + one cached Tesla live call)
   → buildSnapshot (pure: timeline, forecast, cost, advice, warnings)
   → checkSnapshot (pure: returns a list of invariant violations, never throws)
   → toDashboardView (pure: derived fields the UI needs)
   → <Dashboard view={...}/>
```

This is "functional core, imperative shell". `load.ts` is the only file in the chain that touches the DB or network. If there's no site yet, the page renders a bundled `sampleSnapshot` with an "is sample" flag instead of an empty screen.

### Startup order (Docker)

`web` container: `check-env.mjs` (fail fast with readable messages) → `migrate.mjs` (Drizzle migrations) → `node server.js`. The `worker` has `depends_on: web: service_healthy`, so it never starts against an unmigrated database.

### Connecting Tesla (OAuth 2.0 + PKCE)

1. `/api/auth/tesla`: generates a PKCE `code_verifier`, its SHA-256 `code_challenge`, and a random `state`; stores verifier and state in httpOnly cookies (10 min); redirects to `auth.tesla.com`.
2. `/api/auth/callback`: checks `state` against the cookie (CSRF), deletes both cookies, exchanges `code` + `code_verifier` for tokens with HTTP Basic client auth.
3. Encrypts the refresh token (AES-256-GCM) and upserts it into the single-row `credentials` table. The access token stays in memory only.
4. Primes the in-memory client with the fresh access token, lists energy sites, and runs `syncSite` for the first one. A failure there doesn't fail the login, because the credentials are already stored and the worker will retry.

---

## 4. Where the data lives

One SQLite file (`/data/voltops.db` in Docker, on a named volume). Pragmas: `journal_mode=WAL`, `foreign_keys=ON`, `busy_timeout=5000`.

| Table | Key | Contents | Written by |
|---|---|---|---|
| `admin` | `id` (CHECK `id = 1`) | argon2id password hash | `/setup` |
| `credentials` | `id` (CHECK `id = 1`) | encrypted refresh token, IV, scope, `refresh_lock_until` (lease) | OAuth callback, token refresh |
| `sites` | `id`, unique `external_id` | name, timezone, lat/lon, capacity, reserve %, battery count/model, firmware, install date, **backfill cursor** | site sync, worker env settings, backfill |
| `tariff_schedule` | `site_id` | Tesla's tariff JSON, utility, plan name, currency | site sync |
| `energy_intervals` | `(site_id, start)` | 5-minute Wh: solar, load, grid import/export, battery charge/discharge | `syncEnergy`, backfill |
| `samples` | `(site_id, ts)` | instantaneous W + SoC % + grid status, about one per hour | `takeSample` |
| `weather_observed` | `(site_id, hour)` | temp, cloud %, GHI (W/m²), precip | weather jobs |
| `weather_forecast` | `(site_id, issued_at, hour)` | the same, plus rain chance, **as issued** | `syncWeather` |
| `site_events` | `(site_id, at, kind)` | "Firmware 26.26.11", "Batteries: 2" | site sync |
| `fleet_requests` | `month` (`YYYY-MM`) | billable Tesla requests: `total`, `backfill` | Fleet client, backfill |

Design points worth saying out loud:

- **Single-row tables enforced by the database.** `CHECK (id = 1)` on `admin` and `credentials` makes "single household" a schema fact, not an app convention. A second concurrent `/setup` insert fails at the DB.
- **Natural composite keys make writes idempotent.** Every write is `INSERT … ON CONFLICT DO UPDATE` (or `DO NOTHING`). Re-fetching a day, retrying after a crash, or running backfill over a day the hourly sync already wrote all converge to the same rows.
- **Forecasts stored as issued.** `weather_forecast` keeps every issue, keyed by `issued_at`. At read time the loader keeps the latest issue per target hour. This keeps a future backtest honest: you can evaluate a model only with the weather it could have known.
- **No rollup table (ADR 0001).** Hourly figures come from `GROUP BY cast(start / 3600000 as integer) * 3600000` over the 5-minute rows. Less schema and no rollup job to keep consistent. Revisit only if a query is measurably slow.
- **Never pruned.** Energy and weather history is kept for years, because equipment health compares a month with the same month a year earlier.
- **Units are integers.** W, Wh, and cents. kW/kWh only in the UI. No floating-point money.
- **Sign convention** (normalized in the adapter): `batteryW > 0` discharging, `gridW > 0` importing. Invariant `solar + battery + grid ≈ load` within 50 W; the adapter logs a warning when it fails and never "fixes" the data.

**Size:** 288 interval rows per site per day ≈ 105k rows per year, on the order of 10 MB per year including the primary-key index. SQLite is comfortable for decades of one household.

---

## 5. How each feature works

### Live power flow and "cost right now"
`loadSnapshot` calls Tesla `live_status` (cached per site for 60 s in process memory). If that fails, it falls back to the newest `samples` row and adds a warning. `costNow` computes, at the current power and current tariff rate:

- spending = grid import W × import rate
- saving = (home W − grid import W) × import rate (power you didn't have to buy)
- earning = grid export W × export rate

### Today's cost by TOU period
`costToday` classifies each actual hour of today with `tariffAt`, then sums `importWh × rate` per period and `exportWh × export rate` for the credit. `net = Σ cost − export credit`, in whole cents.

### Tariff engine (`src/lib/tariff`)
Reads Tesla's own tariff JSON (seasons → TOU periods → weekday/minute windows; rate tables in $/kWh):
- Seasons can wrap the year (Oct → Mar). Compared as `month * 100 + day`.
- Windows can wrap midnight (`from >= to`).
- Rate = `ALL.ALL` base + `season.period` adder, × 100 → cents.
- `ON_PEAK` → peak, `PARTIAL_PEAK` → mid-peak, everything else → off-peak.
- `endsAt` (when the current period ends) is found by stepping 15 minutes at a time for up to 8 days. Marked with a `ponytail:` comment as a known shortcut.

### 48-hour timeline and forecast (`src/lib/forecast/baseline.ts`)
Covers the whole site-local today and tomorrow (47, 48 or 49 hours across DST). Past hours are actuals from `energy_intervals`; future hours are forecast:

- **Load:** for each hour of the day, the p10/p50/p90 of that hour's load over the last 7 days (nearest-rank percentile).
- **Solar:** learns a site factor `k = Σ solarWh / Σ GHI` per hour of day from the last 7 days (falling back to all hours), then `solar = k × forecast GHI`. This absorbs panel size, orientation, shading and inverter limits without asking the user for any of them. The p10/p90 band comes from the spread of day-level actual/predicted ratios.
- **SoC projection:** a simple dispatch simulation. Surplus charges the battery up to 100%; deficit discharges it down to the backup reserve. No inverter power cap (a known simplification).

### Tonight card: backup reserve advice
The headline feature. The goal: hold enough charge overnight to cover tomorrow's peak-price window instead of buying peak-price grid power.

1. **Peak window** = the hours of tomorrow that the tariff marks as peak.
2. **Tomorrow's high** = max hourly temperature, observed if available, else forecast.
3. **Peak history** (one SQL query with a `VALUES` CTE of day boundaries): average home use inside the peak window over all complete days, and over only the days whose high was within ±3 °C of tomorrow's (needs ≥ 3 such days).
4. **Estimate** = mean of the two averages, or the all-days average alone when there aren't 3 similar days.
5. **Reserve plan:**
   ```
   extraPct  = min(100 − 20, ceil(peakWh × 100 / usableCapacityWh))
   targetPct = 20 + extraPct          // 20% emergency floor
   coveredWh = peakWh, or the capped amount if target hits 100%
   savings   = coveredWh × (peak rate − cheapest off-peak rate) / 1000   [cents]
   ```
6. **Timing:** raise it after today's peak ends (or now, if already past); lower it back to 20% when tomorrow's peak starts, so the battery covers the peak.
7. **Gating:** no advice with fewer than 7 complete days, no tariff, or no peak window. Confidence is "low" with fewer than 3 similar-temperature days, else "medium". The ⓘ popover explains what would change the advice.

A "complete day" means the day has at least as many 5-minute rows as the day has slots: 288 normally, 276 on spring-forward, 300 on fall-back. One rule, used in both JS (`isComplete`) and SQL (`HAVING COUNT(*) >= slots`).

### Equipment health (`src/lib/health`)
Each measurement is `null` ("Learning") until there's enough data.

| Measure | Calculation | Threshold |
|---|---|---|
| Solar vs. baseline | Median `solarWh / GHI` over clear hours (cloud ≤ 10%, GHI ≥ 600) last month, ÷ the same month a year earlier. Needs ≥ 20 clear hours in each. | Watch < 95%, Check < 85% |
| Sunny-day miss | For each of the last 7 days that was clear: expected = Σ GHI × the per-hour median ratio over the prior 60 days (≥ 14 days). Flag if actual < 75% of expected. | Check |
| Battery capacity | Find runs of falling SoC (samples ≤ 75 min apart) that drop ≥ 40 points. Capacity ≈ discharge Wh ÷ points × 100. Median over ≥ 5 runs. | Watch < 90%, Check < 80% of nameplate |
| Round-trip efficiency | Month discharge Wh ÷ charge Wh (≥ 10 days). | Watch < 85% |

Comparing against the site's own past removes the need to model panels, weather or degradation curves.

### History backfill (`src/worker/backfill.ts`)
- Cursor stored on the `sites` row (`backfill_from`, `backfill_cursor`), so it resumes after a restart.
- Starts 8 days back (the hourly sync owns the last 7) and walks toward `installed_on`, skipping days already complete.
- Pauses when `fleet_requests.backfill ≥ TESLA_BACKFILL_MAX_PER_MONTH` (2,500) or `total ≥ TESLA_MONTHLY_REQUEST_CAP` (4,500). The counters reset naturally with the UTC month key.
- Auth and rate-limit errors never advance the cursor. Any other error on the same day 3 times skips that day (counter kept in memory).
- Up to 10 steps per minute, so two years of history (~730 requests) finishes in a bit over an hour.

### Request budget (the number to remember)
Steady state per site: 2 requests per hour (`calendar_history` + `live_status`) × 24 × 30 = **1,440 per month**, plus ~30 `site_info`. Tesla's monthly credit covers roughly 5,000. The Fleet client counts every response with status < 500 except the token endpoint, because that's what Tesla bills.

---

## 6. Security

- **Password:** argon2id (memory-hard; resists GPU cracking).
- **Session:** cookie value `admin.<HMAC-SHA256>`, verified with `crypto.timingSafeEqual` after a length check. httpOnly, `SameSite=Lax`, `Secure` in production, 30 days.
- **Tesla tokens:** refresh token encrypted with AES-256-GCM, random 96-bit IV per encryption, 16-byte auth tag appended (tampering fails decryption). Access token never written to disk.
- **OAuth:** PKCE (S256) plus a `state` cookie against CSRF.
- **Logging:** errors log Tesla's `error` code and a path template like `/api/1/energy_sites/{siteId}/live_status`, never bodies, tokens or real site IDs.
- **Env:** zod-validated at startup; secrets have minimum lengths (`SESSION_SECRET` ≥ 32, key = 64 hex chars).
- **Raw SQL:** the two hand-written queries that inline values (`completeDays`, `peakAverage`) only inline numbers checked by `Number.isSafeInteger` and dates matching `^\d{4}-\d\d-\d\d$`. Everything else is parameterized by Drizzle.
- **Advisory only:** no code path writes to the Powerwall, and the OAuth scope doesn't include `energy_cmds`.

---

## 7. Engineering practices

- **Pure-function core.** Forecast, advisor, tariff, health, snapshot builder and time helpers take data and return data. Tests run without a DB or network.
- **Dependency injection without a framework.** Jobs take `{ db, source, fetch, now }`. Tests pass a fake `fetch`, a throwaway SQLite file in a temp directory, and a fixed `now`.
- **Recorded fixtures.** Real (anonymized) Tesla and Open-Meteo responses in `fixtures/`; adapter tests and the demo seed use them.
- **Contract checker.** `checkSnapshot` encodes the snapshot invariants (energy balance within 50 Wh, p10 ≤ p50 ≤ p90, actual hours precede forecast hours, reserve matches the formula). The page logs violations rather than crashing.
- **Glossary and ADRs.** `GLOSSARY.md` fixes terms (Site, Home use, Site-local day). ADRs record changed decisions.
- **AI-assisted workflow.** The `team/` folder holds specs, design revisions and a kanban board (backlog → doing → gate → done) for an orchestrated set of agents: a tester writes failing tests from a brief, an implementer makes them pass, a separate reviewer gates it. Be ready to talk about this: what you delegated, how you reviewed, where it went wrong.

---

## 8. Known weaknesses (own these before the interviewer finds them)

Naming your own trade-offs reads as seniority. Each comes with the fix.

1. **The web process also calls Tesla.** Page loads call `live_status` (60 s cache), and so does `/api/powerwall/live`. That contradicts the "only the worker calls Tesla" rule, and those calls aren't in the 1,440 estimate. *Fix:* have the worker poll `live_status` more often into `samples` and make the web read-only, or keep the call but include it in the estimate.
2. **The README is stale on backfill speed.** It says one request a minute; since the last merge it's up to 10 per tick.
3. **Sessions can't be revoked.** The cookie is a static signed `"admin"`; the only logout-everywhere is rotating `SESSION_SECRET`. *Fix:* sign `admin:<issuedAt>` and store a "sessions valid after" timestamp.
4. **`putIntervals` isn't wrapped in a transaction.** Each of 288 rows commits separately (`putObserved` does use one). *Fix:* one `db.transaction`; faster, and a day is written atomically.
5. **`tariffAt` does more than its callers need.** `costToday` and `peakWindow` only need the period, but each `tariffAt` call also scans up to 768 steps for `endsAt`. *Fix:* call `classify` directly there.
6. **Equipment health recomputes ~14 months of data on every page load.** Fine for one household; *fix* is to compute it once a day in the worker and store the result.
7. **The forecast has no backtest yet.** `accuracy` is empty. The load model ignores weekday vs. weekend and temperature.
8. **Only the first site is shown,** and backfill only runs for the first site with an install date.
9. **Unused tRPC scaffolding.**
10. **Known bug: energy days older than 7 days are never re-fetched.** The hourly `syncEnergy` re-fetches only today and any incomplete day in the last 7. The backfill can't reach anything newer than where it started: `backfillFrom` is set once, to "today − 8" on its first run, and its cursor only walks backwards to the install date, then stops. A day that is still incomplete when it ages out of the 7-day window stays empty for good. One failed hour can't cause this, since a day gets about 168 hourly retries. A long outage can: a refresh token that expires while nobody reconnects Tesla for over a week, a server that's off for more than a week, or a week of Tesla errors. Days the backfill skips after 3 failures are also left empty. *Fix:* a gap sweep in the worker. Find incomplete days between the install date and today − 8 with one SQL query (the same `COUNT(*) >= slots` rule `completeDays` uses), and re-fetch them under the existing backfill budget and cap.
11. **Missed live readings and forecasts can't be recovered.** Tesla has no way to fetch an old `live_status`, so a missed hour has no row in `samples`. The timeline then shows the *current* battery % for that past hour (it should show a gap), and a missed sample splits the discharge runs that battery-health uses. A missed Open-Meteo forecast issue is also gone, though the next issue covers the same hours. Observed weather does fill itself in: `fillWeatherGaps` refills any past day that has energy but is missing weather.

---

## 9. Interview questions with strong answers

### System design (this project)

**Q: Walk me through the architecture.**
Two processes sharing one SQLite file. The worker owns ingestion: an hourly Tesla sync, a 3-hourly weather sync, a daily site sync, and a budget-limited backfill. The web app is a Next.js server that, per page load, reads the DB, builds a snapshot through pure functions, validates it, and renders. Splitting them means a slow or failing Tesla call never blocks a page, and all polling and budget logic lives in one place.

**Q: Why SQLite and not Postgres?**
The deployment target is one household on a Pi or NAS. SQLite needs no server, no credentials, and backup is copying a file. The data volume is ~10 MB per year. WAL mode gives concurrent readers alongside one writer, which matches the workload: one process mostly writing, one mostly reading. I'd move to Postgres if I needed multiple writers at high rates, or many households in one database.

**Q: Two processes write to the same SQLite file. How is that safe?**
SQLite serializes writers with a file lock; WAL means readers never block on the writer. `busy_timeout = 5000` makes a writer wait up to 5 s for the lock instead of failing. Writes are short, synchronous statements (better-sqlite3), so lock hold times are milliseconds. And every write is an idempotent upsert, so a retry is always safe.

**Q: How do you avoid two processes refreshing the Tesla token at the same time?**
Tesla rotates the refresh token on every use, so a double refresh can leave one process holding a dead token. Two layers:
- *In-process:* a single-flight promise (`inflight ??= refresh()`), so concurrent callers share one refresh.
- *Cross-process:* a lease in the DB. A short transaction sets `refresh_lock_until = now + 30 s` only if no unexpired lease exists, and reads the current encrypted refresh token in the same transaction. The other process polls every 250 ms for up to 35 s. After the refresh, the new token is stored and the lease cleared; on failure the lease is cleared too.

Why a lease and not a transaction around the whole thing: better-sqlite3 transactions are synchronous, so you can't hold one across an async HTTP call. And a lease with a TTL recovers by itself if the process crashes mid-refresh.

**Q: How does the system stay under Tesla's billing budget?**
Metering at the single choke point: every Fleet API response below 500 increments `fleet_requests.total` for the current UTC month, in the same function that makes the call. The backfill checks both its own sub-budget and the total cap before every step, and counts a request only if `total` actually went up (so network failures that Tesla never billed aren't counted). Steady-state use is designed to be ~1,440 per month, well under the ~5,000 credit.

**Q: What happens if the worker crashes in the middle of a backfill?**
Nothing is lost. The cursor is persisted on the `sites` row after each successful day. Each day's write is an upsert keyed by `(site_id, start)`, so re-fetching it is harmless. On restart, the walk skips days that are already complete. The only in-memory state is the "skip after 3 failures" counter, which resets, so a bad day just gets 3 more tries.

**Q: How do you handle time zones and daylight saving?**
Store UTC milliseconds everywhere. Every site has an IANA timezone. Day boundaries come from `localMidnight(date, tz)`, computed with `Intl.DateTimeFormat` and a two-pass offset correction, so it's correct on DST days. A site-local day can be 23, 24 or 25 hours; the timeline is 47, 48 or 49 rows, and the code never indexes by position. The complete-day rule uses the day's actual 5-minute slot count (276/288/300). There are tests for DST days.

**Q: Why store weather forecasts with `issued_at` instead of overwriting?**
For honest evaluation. If you later backtest a solar model using the weather that actually happened, you're giving it information it couldn't have had at prediction time, and it will look better than it is. Keeping every issue lets a backtest use exactly the forecast that existed at the time.

**Q: Why no hourly rollup table?**
A rollup is a second copy of the truth that a job has to keep in sync, and handle late or corrected data for. The base table is small enough that `GROUP BY` over 5-minute rows is fast, so I wrote an ADR to skip it and add one only if a query is measurably slow.

**Q: How would you test the forecast?**
Pure function, so tests pass in synthetic history and a GHI forecast and assert outputs. To know if it's *good*: a backtest over stored history that, for each past day, forecasts using only data available the evening before (that's why forecasts are stored as issued), and reports MAE/MAPE against a naive baseline (same hour last week for load, yesterday for solar). A model that doesn't beat the baseline doesn't ship.

**Q: The reserve advice: why this formula and not an optimizer?**
Explainability and trust. Users must manually change a setting on their battery, so they need to see why. "Your usual peak use is 9.3 kWh; on days near 85 °F it's 11.6 kWh" is checkable. A linear program over hourly prices and SoC would be more optimal, and the output shape (target %, times, savings, reasons) is designed so it could replace the rule without changing the UI.

### Scaling (what if this became a hosted product?)

**Q: How would you scale this to 100,000 households?**
Walk through it by layer.
- *Ingestion:* 100k sites × ~2 requests/hour ≈ 55 requests/s on average. Replace the single `setInterval` loop with a job queue (e.g. BullMQ/SQS) that schedules a job per site, with jitter so everything doesn't fire at :02 past the hour. Workers become stateless and horizontally scalable. Per-token rate limiting and exponential backoff on 429s.
- *Storage:* 288 rows/site/day × 100k ≈ 29M rows/day, ~10B per year. Move to Postgres with TimescaleDB (hypertables partitioned by time, compression, continuous aggregates). At that scale, a rollup table *does* earn its place, and I'd write the ADR reversing 0001.
- *Reads:* the dashboard snapshot is expensive (14 months of health data). Precompute the slow parts (health, peak history) in the worker once a day per site; cache the snapshot per site with a short TTL; keep the web tier stateless behind a load balancer.
- *Secrets:* per-tenant envelope encryption with a KMS instead of one env key.
- *Tesla:* the self-hosted model makes each user bring their own developer app. A hosted product would use one app, so you pay every user's API bill. That's the business problem the self-hosted design avoids.

**Q: What breaks first as data grows for one household?**
Not storage. Per-request computation: `equipmentHealth` scans ~14 months of hourly rows and samples on every page load, and the tariff `endsAt` scan runs per hour inside cost calculations. Both are fixed by computing once (worker, daily) or calling the cheaper classifier.

**Q: How would you go from hourly to near-real-time (10 s) updates?**
Polling the cloud API every 10 s would blow the budget (~260k requests/month). The planned answer is the local gateway: the pypowerwall proxy on the LAN, free and high-resolution, behind the same `DataSource` interface. For pushing updates to the browser: Server-Sent Events from the web process, fed by a cheap "latest sample" read or an in-process notification, rather than WebSockets, since data only flows one way.

**Q: How would you add more data sources?**
That's what the `DataSource` interface is for: `listSites`, `getSiteInfo`, `getLiveStatus`, `getHistory`, all returning canonical units and signs. A new adapter (local gateway, replay, a third-party proxy) normalizes in its mapper and is tested against recorded fixtures. Nothing downstream changes.

### Reliability and operations

**Q: How does the app behave when Tesla is down?**
The worker logs a typed error (`SourceUnavailable`, `RateLimited`, `AuthExpired`) per job and keeps going. The next hourly run re-fetches any of the last 7 days that are still incomplete, so short outages heal themselves. The page falls back to the last stored sample and shows "Live reading unavailable" plus "Energy history is N h behind" warnings.

**Q: A sync job fails. Does the missing data ever get filled in?**
It depends on the data type. That's the honest answer, and it includes a known bug.
- *Energy totals (`calendar_history`):* yes, for 7 days. Today is re-fetched every hour, and any incomplete day in the last 7 is re-fetched too. Writes are upserts, so retrying is safe. **Known bug:** a day that's still incomplete after 7 days is never fetched again. The hourly sync stops looking at it, and the backfill only walks backwards from the point where it started, so nothing covers that day. It takes a week-long outage to trigger, for example an expired token nobody reconnects. The fix is a gap sweep: one SQL query for incomplete days between the install date and a week ago, re-fetched under the backfill budget.
- *Live readings (`live_status`):* no. It's an instant reading, and Tesla can't return an old one. The cost is a gap in the battery-% history, which the timeline currently papers over with the current battery %. It should show a gap.
- *Weather:* observed weather refills itself, because a job every 3 hours finds past days with energy but missing weather and fetches them from the forecast or archive API. A missed forecast issue is lost, but the next one covers the same hours.

What this shows: idempotent writes make retries free, but retries only help if something re-checks for gaps. Here the re-check covers only 7 days.

**Q: How do you know the data is correct?**
Invariants checked at two layers. The adapter warns when `solar + battery + grid ≠ load` by more than 50 W. `checkSnapshot` verifies energy balance per hour, percentile ordering, timeline ordering, and that the displayed reserve matches the formula. Violations are logged, never silently corrected, because a silent fix hides an adapter bug.

**Q: Why idempotent writes everywhere?**
Because the failure mode of a poller is retries and overlaps: a crash mid-day, a restart, backfill and hourly sync touching the same day. With natural keys plus upserts, the end state is the same regardless of how many times something ran.

**Q: How do you deploy and migrate safely?**
Docker image runs env validation, then Drizzle migrations, then the server. The worker waits for the web container's health check, so it never sees an old schema. Migrations are append-only; an applied one is never edited.

### Security

**Q: Why argon2id over bcrypt?**
Argon2id is memory-hard, so GPU and ASIC cracking is much more expensive, and it's the current OWASP recommendation. For one admin password, either is fine; argon2id is the better default.

**Q: Why AES-GCM, and what goes wrong if you reuse an IV?**
GCM gives confidentiality and integrity: the auth tag means a modified ciphertext fails to decrypt instead of producing garbage. IV reuse with the same key is catastrophic for GCM: it leaks the XOR of plaintexts and lets an attacker forge tags. That's why each encryption uses a fresh random 96-bit IV, stored next to the ciphertext.

**Q: Why PKCE when you have a client secret?**
Defense in depth. PKCE binds the authorization code to the browser session that started the flow, so an intercepted code (logs, referrer, a malicious redirect) is useless without the verifier. `state` separately protects against CSRF login.

**Q: Weaknesses in your auth?**
Sessions aren't revocable without rotating the secret, and there's no login rate limiting. For a LAN-only single-user app the risk is low, but I'd add a session epoch and a simple attempt limiter before exposing it to the internet.

### Behavioral and judgment

**Q: Tell me about a design decision you reversed.**
Options from this repo: the rollup table (planned, then dropped by ADR), or backfill pacing (one request a minute, then 10 per tick once the budget check proved sufficient). Use STAR: what you assumed, what the data showed, what you changed, the result.

**Q: What would you do differently?**
Remove the scaffolding I didn't use (tRPC) earlier. Keep the web process strictly read-only so the request budget has one owner. Build the forecast backtest before the forecast UI, so accuracy is visible from day one.

**Q: How did you use AI tools on this project, and how did you keep quality up?**
Talk about the `team/` workflow: written specs and briefs, test-first agents, and a separate reviewer gate, with every change landing as a commit you reviewed. Be concrete about a time an agent's output was wrong and how the tests or review caught it.

**Q: How do you decide what not to build?**
Point to the non-goals: no accounts, billing, telemetry or vehicle features. And to the simplifications marked with `ponytail:` comments, each naming its ceiling and the upgrade path (15-minute tariff scan, per-process live cache, no inverter cap in the SoC simulation).

---

## 10. Numbers to have ready

| Fact | Value |
|---|---|
| Interval resolution | 5 min (288 rows/day; 276/300 on DST days) |
| Tesla polling | Hourly at ≥ :02; weather every 3 h; site info daily |
| Steady-state Tesla requests | ~1,440/month/site (credit covers ~5,000) |
| Backfill limits | 2,500/month backfill, 4,500/month total, ≤ 10/min |
| Live cache | 60 s, per process |
| Energy balance tolerance | 50 W (live) / 50 Wh (hourly) |
| Advice needs | ≥ 7 complete days; similar-temp needs ≥ 3 days within ±3 °C |
| Emergency reserve floor | 20% |
| Token refresh lease | 30 s; waiters poll every 250 ms for up to 35 s; refresh when < 5 min of life left |
| Storage | ~105k interval rows ≈ ~10 MB per site per year |
| Tests | 41 test files, no network |
