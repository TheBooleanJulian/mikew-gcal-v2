<div align="center">

# mikew-gcal-v2

**Scrapes a busker's performance schedule daily and syncs it automatically to Google Calendar.**

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?logo=flask&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Zeabur](https://img.shields.io/badge/-Zeabur-6C5CE7)
![License](https://img.shields.io/badge/license-AGPLv3%20%2B%20Commercial-00D4C8.svg)

</div>

> **Archived (December 2026).** Superseded by [mikew-gcal-v3](https://github.com/TheBooleanJulian/mikew-gcal-v3). This
> repository is read-only and the Zeabur service is gone.
> **Demo:** [mikew-gcal-v2.thebooleanjulian.dev](https://mikew-gcal-v2.thebooleanjulian.dev). It hosts the status
> dashboard as a static page. With no backend behind it, every button returns a sample response shaped like the real API.

---

## What it does

Scrapes a busker's profile page (JavaScript-rendered) daily at 11 PM Singapore time (GMT+8) using Playwright, then creates the upcoming performance events in a configured Google Calendar. Redis is used for hash-based deduplication, so events are never double-created even after container restarts or redeployments. A lightweight Flask API and HTML status dashboard let you monitor state and trigger manual runs without touching the server. This is the second iteration of the tool — it moves scraping to Playwright and syncing state to Redis, replacing [mikew-gcal-v1](../mikew-gcal-v1)'s file-based approach; [mikew-gcal-v3](../mikew-gcal-v3) later replaces this again with a Telegram-first bot.

## Features

- **Playwright scraping** — handles JavaScript-rendered schedule content; falls back to `requests`/BeautifulSoup if Playwright fails
- **Duplicate prevention** — hash-based deduplication stored in Redis, persists across redeployments
- **Distributed locking** — prevents multiple container instances running the job simultaneously
- **Daily cron scheduling** — APScheduler fires at 11 PM SGT; optional sync/reconciliation job to reconcile Redis with Google Calendar
- **Retry logic** — exponential backoff on scraping and Google Calendar API failures
- **Metrics tracking** — scrape count, events created, and error counts stored in Redis
- **Status dashboard** — `site/index.html` web UI for monitoring state, viewing scraped data, and triggering manual operations
- **Flexible credentials** — service account JSON via file path (local) or `GOOGLE_CREDENTIALS_JSON` env var (Zeabur deployment)
- **Graceful shutdown** — handles container stop signals cleanly

## Tech Stack

| Layer | Choice |
|---|---|
| Backend | Flask + APScheduler |
| Scraping | Playwright (Chromium) + BeautifulSoup fallback |
| Storage | Redis |
| Calendar | Google Calendar API v3 (service account) |
| Frontend | Single-file HTML (`site/index.html`, served by Flask at `/`) |
| Hosting | Zeabur (Docker, GitHub CI/CD) |

## Screenshots

The status dashboard, shown here in the archived demo with sample responses:

![Status dashboard](docs/screenshots/01-dashboard.png)

After **Get Status** and **Get Raw Scrape Data**:

![Status and scrape output](docs/screenshots/02-status-and-scrape.png)

Run the demo locally with `python -m http.server -d site`. When the API returns no JSON, the page switches to sample data.
The sample scrape reply also lists events, which the real `/scrape` reply did not.

## Quick Start

```bash
git clone https://github.com/TheBooleanJulian/mikew-gcal-v2
cd mikew-gcal-v2
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
playwright install chromium
cp .env.example .env
# Edit .env with your values (see Configuration below)
python main.py
```

For local development, place your Google service account JSON at `./credentials/service-account.json`.

## Configuration

| Variable | Required | Description |
|---|---|---|
| `BUSKER_URL` | Yes | URL of the busker profile page to scrape |
| `CALENDAR_ID` | Yes | Google Calendar ID to write events into |
| `GOOGLE_CREDENTIALS_PATH` | Local only | Path to service account JSON file (default: `./credentials/service-account.json`) |
| `GOOGLE_CREDENTIALS_JSON` | Deployment | Full service account JSON content (use instead of file path on Zeabur) |
| `REDIS_HOST` | Yes | Redis host (default: `localhost`) |
| `REDIS_PORT` | Yes | Redis port (default: `6379`) |
| `REDIS_PASSWORD` | No | Redis password if auth is enabled |
| `TIMEZONE` | No | Timezone for scheduling (default: `Asia/Singapore`) |
| `LOG_LEVEL` | No | Logging verbosity (default: `INFO`) |
| `EVENT_TTL_DAYS` | No | Days to retain event hashes in Redis (default: `90`) |
| `PORT` | No | Port for the Flask API (default: `8080`) |

> **Note:** `BUSKER_URL` and `CALENDAR_ID` should be treated as sensitive — do not commit them to version control.

## Project Structure

```
mikew-gcal-v2/
|-- main.py              # Entry point: starts scheduler + Flask API thread
|-- api.py               # Flask API (health check, manual trigger endpoints)
|-- scheduler.py         # APScheduler cron job setup
|-- scraper.py           # Playwright scraper with requests fallback
|-- calendar_manager.py  # Google Calendar API integration
|-- redis_manager.py     # Redis connection, deduplication, locking, metrics
|-- sync_manager.py      # Reconciliation logic (Redis <-> Google Calendar)
|-- config.py            # Config loading and validation
|-- utils.py             # Logging helpers
|-- site/index.html      # Status dashboard (Flask serves it at /; also the static archive demo)
|-- wrangler.jsonc       # Cloudflare Workers static assets for the archive demo
|-- credentials/         # Local service account JSON (gitignored)
|-- Dockerfile
|-- requirements.txt
`-- .env.example
```

## Google Calendar Setup

1. Create a Google Cloud project and enable the Google Calendar API
2. Create a service account with Calendar scope and download its JSON key
3. Share the target calendar with the service account email (grant "Make changes to events")
4. Copy the calendar ID from calendar settings → use as `CALENDAR_ID`
5. For local use: place JSON at `./credentials/service-account.json`
6. For Zeabur: set `GOOGLE_CREDENTIALS_JSON` to the full JSON content as an env var

## Deployment

Deployed on Zeabur via Docker. Push to `main` triggers a build and deploy. Set all required environment variables (including `GOOGLE_CREDENTIALS_JSON`) in the Zeabur dashboard — no file mounts needed.

## Status / Roadmap

- [x] Playwright scraping with requests fallback
- [x] Redis deduplication and distributed locking
- [x] Google Calendar event creation
- [x] APScheduler daily cron (11 PM SGT)
- [x] Flask API with health check and manual trigger
- [x] Status dashboard (`site/index.html`)
- [x] `GOOGLE_CREDENTIALS_JSON` support for Zeabur deployment
- [ ] Multi-busker support

## Changelog

- **2026-12-22**: Moved the dashboard to `site/index.html` and added a sample-data fallback, screenshots and the archive
  site. The dashboard now shows service state when `/health` answers 503 too. Archived.
- **2026-07-18** — Rewrote README with clearer structure and current feature set; switched project to dual AGPLv3 + commercial licensing
- **2026-01-05** — Fixed Google Calendar auth on deployed container; stabilised Playwright browser detection across system and Playwright-managed installs; added Dockerfile symlinks for reliable Chromium resolution
- **2026-01-03/04** — Added `requests`/BeautifulSoup fallback path when Playwright fails; multiple Playwright launch fallback strategies; Docker disk usage optimisation; `status.html` dashboard with manual trigger API endpoints; `GOOGLE_CREDENTIALS_JSON` support for credential-free deployment
- **2026-01-01/02** — Improved event extraction and schedule parsing; added `pytz` dependency; hid sensitive env vars (`BUSKER_URL`, `CALENDAR_ID`); added manual testing scripts; added MIT license (superseded by the dual AGPLv3/commercial license above)

## License

This project is dual licensed.

- Community Edition — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- Commercial License — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).

---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a></sub>
</div>
