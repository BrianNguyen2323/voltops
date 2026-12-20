<h1 align="center">VoltOps</h1>

<p align="center">
  A self-hosted companion dashboard for Tesla Solar + Powerwall owners.<br/>
  Live energy data, weather, usage patterns, and clear advice, all on your own server.
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" />
  <img alt="Node 22" src="https://img.shields.io/badge/Node-22-339933?logo=nodedotjs&logoColor=white" />
  <img alt="No telemetry" src="https://img.shields.io/badge/telemetry-none-brightgreen" />
</p>

<p align="center">
  <img alt="The VoltOps home dashboard showing live power flow, tonight's reserve advice, and peak-hour estimates" src="docs/images/home-hero.png" width="900" />
</p>

---

## Contents

- [What is VoltOps](#what-is-voltops)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start (Docker)](#quick-start-docker)
- [Try the demo (no Powerwall needed)](#try-the-demo-no-powerwall-needed)
- [Local development](#local-development)
- [Configuration](#configuration)
- [Connecting Tesla](#connecting-tesla)
- [How it works](#how-it-works)
- [Project layout](#project-layout)
- [Roadmap](#roadmap)
- [Privacy and security](#privacy-and-security)
- [License](#license)

## What is VoltOps

VoltOps is an **open-source, self-hosted** dashboard for Tesla Solar and Powerwall owners. You run one instance per household on a home server, NAS, Raspberry Pi, or cheap VPS.

It collects live energy data from your own Tesla system, logs the weather for your location, learns your usage patterns, and turns them into plain-language advice with the reasoning shown. Your Tesla credentials and energy data stay on your instance.

> [!IMPORTANT]
> **VoltOps is advisory only.** It never writes to your Powerwall. Any future write (backup reserve, operation mode) will be opt-in and guarded.

**Non-goals.** VoltOps will not have accounts or sign-up, billing, telemetry, marketing pages, or vehicle features.

## Features

Everything below lives on one page, `/home`. It works on a phone and on a desktop.

### Live power flow and cost

The **Right now** diagram shows power moving between solar, home, Powerwall and grid, with the battery charge level. Next to it are the current grid price, what your home is saving or earning this hour, and today's cost split by time-of-use period from your Tesla tariff.

### Reserve advice you can check

<img align="right" alt="The Tonight card recommending a 69% backup reserve, with the reasoning and tomorrow's weather" src="docs/images/tonight.png" width="300" />

The **Tonight** card tells you what backup reserve to set before tomorrow's peak hours, and when to lower it again. It shows the inputs behind the number:

- your usual peak-hour use over the last 7 days;
- your use on past days with a similar forecast high;
- tomorrow's weather and expected solar;
- the money saved compared with doing nothing.

A confidence level says how much history backs the advice. The ⓘ button explains what would change it.

The **Peak hours** tile estimates today's and tomorrow's use in the peak window, and how much of today's you have already used.

<br clear="right"/>

### Today, tomorrow, and the last 7 days

![A 48-hour chart of home use and solar, with tomorrow's forecast as a dashed line and peak price hours shaded](docs/images/timeline.png)

A 48-hour timeline puts today's actual home use and solar next to tomorrow's forecast, with the likely range and the peak-price hours shaded. Below it are today's totals, your self-powered percentage, and a 7-day bar chart.

### Your system and equipment health

![The Your system section listing two Powerwall 3 batteries, a 9.4 kW solar array, and the utility plan](docs/images/your-system.png)

**Your system** lists your batteries, storage, power, backup reserve, firmware, solar array size, best hour so far, and utility plan, plus a log of changes. **Equipment health** tracks battery and solar performance against your own baseline. It shows "Learning" until there is enough history to compare.

### Full history, inside your Tesla budget

- The worker keeps every reading. Energy history is never pruned.
- A one-time **history backfill** fetches past days back to your install date. It makes at most one request a minute and stops at a monthly budget you set (see [Configuration](#configuration)).
- Past weather gaps are filled from Open-Meteo's archive, so backfilled days can feed the similar-weather comparison.
- The footer shows the expected Tesla requests per month.

<details>
<summary>Full dashboard (desktop and mobile)</summary>

<p>
  <img alt="The full VoltOps dashboard on a desktop" src="docs/images/home-desktop.png" width="640" />
  <img alt="The top of the VoltOps dashboard on a phone" src="docs/images/home-mobile.png" width="260" />
</p>

</details>

## Tech stack

| Area | Technology |
|---|---|
| Language | TypeScript (strict), Node 22, pnpm 9 |
| Web app | Next.js 15 (App Router), React 19, tRPC |
| UI | Tailwind CSS, shadcn/ui (Radix), Recharts, Hugeicons |
| Database | SQLite in WAL mode, Drizzle ORM, better-sqlite3 |
| Background jobs | A separate Node worker process |
| Auth | argon2id password hash and a signed session cookie |
| Validation | zod at every boundary (env, Tesla, Open-Meteo, forms) |
| Data sources | Tesla Fleet API, Open-Meteo (forecast and archive) |
| Tests | Vitest, `node --test` for scripts |
| Packaging | Docker Compose (`web` + `worker`, one shared volume) |

## Quick start (Docker)

You need Docker with Compose and a Tesla developer app (see [Connecting Tesla](#connecting-tesla)).

```bash
cp .env.example .env        # fill in the values (see Configuration)
docker compose up -d --build
```

1. Open http://localhost:3000. On first run you are sent to `/setup` to create the admin password.
2. Click **Connect Tesla** and sign in.
3. Watch the worker with `docker compose logs -f worker`.

After you change `.env`, run `docker compose up -d --build --force-recreate` so both containers pick up the new values.

## Try the demo (no Powerwall needed)

Demo mode fills a database with 8 days of bundled replay data. The screenshots above come from it.

> [!WARNING]
> Give the demo its **own database**. `/home` shows the first site in the database, so do not seed the demo into your real `./data/voltops.db`.

The app validates `.env` at startup, so the demo still needs one. Placeholder Tesla values are fine. Generate the two secrets as shown in [Configuration](#configuration).

bash:

```bash
export DATABASE_PATH=./data/demo.db
pnpm install
pnpm db:migrate && pnpm seed:replay
pnpm dev -p 3001
```

PowerShell:

```powershell
$env:DATABASE_PATH = "./data/demo.db"
pnpm install
pnpm db:migrate; pnpm seed:replay
pnpm dev -p 3001
```

Open http://localhost:3001/home and create a throwaway admin password. To reset the demo, delete `data/demo.db`. The demo data is anchored to the time you seed it, so seed again to refresh it.

## Local development

You need Node 22 and pnpm 9. Building `better-sqlite3` may need a C/C++ toolchain.

```bash
pnpm install
cp .env.example .env        # fill it in
pnpm dev                    # runs migrations first
pnpm worker                 # in a second terminal
```

| Command | What it does |
|---|---|
| `pnpm dev` | Dev server (Turbopack). Runs migrations first |
| `pnpm worker` | Builds and runs the background worker |
| `pnpm build` / `pnpm start` | Production build and server |
| `pnpm db:migrate` | Applies database migrations |
| `pnpm db:generate` | Generates a migration from the Drizzle schema |
| `pnpm db:studio` | Opens Drizzle Studio |
| `pnpm seed:replay` | Seeds the replay demo data, then exits |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm test:scripts` | Tests for the helper scripts in `scripts/` |
| `pnpm check` | Lint plus typecheck |
| `pnpm format:check` | Prettier check |
| `pnpm verify:tesla` | Read-only Tesla check. Re-records `fixtures/fleet-api/` |

> [!TIP]
> Without a full `.env`, run lint as `SKIP_ENV_VALIDATION=1 pnpm lint`. The env schema is checked at import time.

## Configuration

Copy `.env.example` to `.env`. `src/env.schema.js` validates every value at startup and fails with a readable message.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `TESLA_CLIENT_ID` | yes | | Client ID of your Tesla developer app |
| `TESLA_CLIENT_SECRET` | yes | | Client secret of your Tesla developer app |
| `TESLA_REDIRECT_URI` | yes | `http://localhost:3000/api/auth/callback` | OAuth callback. Its port must match `VOLTOPS_PORT` |
| `SESSION_SECRET` | yes | | Session signing secret, at least 32 characters |
| `VOLTOPS_SECRET_KEY` | yes | | 64 hex characters. AES-256-GCM key for stored Tesla tokens |
| `DATABASE_PATH` | no | `./data/voltops.db` | SQLite file (`/data/voltops.db` in Docker) |
| `VOLTOPS_PORT` | no | `3000` | Host port for the web UI |
| `AUTH_DISABLED` | no | | `true` turns off the login. LAN-only setups only |
| `TESLA_FLEET_BASE_URL` | no | North America | Fleet API region base URL |
| `SITE_LATITUDE`, `SITE_LONGITUDE` | no | | Location for weather. Two decimal places are enough |
| `SITE_PANEL_COUNT`, `SITE_PANEL_WATTS` | no | | Your panels. Tesla has no panel data |
| `TEMPERATURE_UNIT` | no | | `F` or `C` |
| `TESLA_BACKFILL_MAX_PER_MONTH` | no | `2500` | History backfill requests per month. `0` turns the backfill off |
| `TESLA_MONTHLY_REQUEST_CAP` | no | `4500` | The backfill pauses when all Tesla requests this month reach this cap |
| `VOLTOPS_DEMO` | no | | `true` seeds replay data when no Tesla site exists |

Generate each secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Run it twice: once for `VOLTOPS_SECRET_KEY` and once for `SESSION_SECRET`.

> [!CAUTION]
> **Keep secrets out of git.** Do not commit `.env` or paste it into issues. If a value contains `$`, wrap it in single quotes, because Docker Compose interpolates `$`.

## Connecting Tesla

VoltOps uses the official **Tesla Fleet API**. You bring your own developer app:

1. Create an app at developer.tesla.com and note its client ID and secret.
2. Set `TESLA_REDIRECT_URI` to the callback URL your instance is reachable at, and register the same URL in the app.
3. Start VoltOps and click **Connect Tesla**. It requests the scopes `openid email offline_access energy_device_data`.

> [!NOTE]
> Tesla bills the Fleet API per request, and its monthly credit covers about 5,000 requests. In steady state VoltOps makes about 1,440 requests per month per site: one `calendar_history` and one `live_status` each hour. While the history backfill runs, it adds up to `TESLA_BACKFILL_MAX_PER_MONTH` more and stops at `TESLA_MONTHLY_REQUEST_CAP`. Check your Tesla developer dashboard for actual usage.

## How it works

```mermaid
flowchart LR
    TESLA["Tesla Fleet API<br/>(your developer app)"]
    OPENMETEO["Open-Meteo<br/>(weather, no key)"]
    WORKER["worker<br/>(hourly Tesla sync, daily site sync,<br/>3-hourly weather, backfill)"]
    DB[("SQLite (WAL)<br/>voltops-data volume")]
    WEB["web<br/>Next.js /home"]
    USER["Browser<br/>(your LAN)"]

    TESLA -->|calendar_history, live_status, site_info| WORKER
    OPENMETEO -->|forecast + archive| WORKER
    WORKER -->|writes| DB
    DB -->|reads| WEB
    WEB -->|dashboard + advice| USER
```

Only the worker calls Tesla, so polling and the request budget live in one place. The web process reads the database and builds one dashboard snapshot per page load. `docs/dashboard-snapshot.md` describes that contract.

## Project layout

```
src/
  app/          Next.js pages and API routes (/home, /setup, /login, /api/auth/*)
  components/   Dashboard and shadcn/ui components
  lib/          Pure logic: advisor, forecast, health, tariff, weather, sources (Fleet API), time
  server/       Server-only: database (Drizzle), energy history, snapshot builder, replay seed
  worker/       Background worker and its jobs (sync, weather, backfill)
drizzle/        SQL migrations
fixtures/       Recorded, anonymized API responses and replay data
scripts/        Migrations, env check, Docker smoke test, Tesla helpers
docs/           ADRs, the snapshot contract, README images
```

## Roadmap

- Power outage history from Tesla's `backup_history`
- More screens: Plan, Trends, Accuracy, Settings, and Health
- Better load and solar forecasts, backtested against a naive baseline
- Local gateway source through the pypowerwall proxy (no Tesla account needed)
- An in-app tariff editor
- Home Assistant and MQTT export
- Opt-in automation with guardrails (later, not started)

## Privacy and security

- **No telemetry.** VoltOps only calls Tesla (your data, your credentials) and Open-Meteo (weather, no account).
- **Single admin.** One password, stored as an argon2id hash, with a signed session cookie.
- **Encrypted tokens.** Tesla tokens are encrypted at rest with AES-256-GCM using `VOLTOPS_SECRET_KEY`.
- **Your data stays home.** Energy history lives in your SQLite file.

## License

**Not chosen yet.** Do not assume a license until one is added to this repository.
