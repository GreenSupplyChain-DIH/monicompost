# MoniCompost

MoniCompost is a FastAPI service that analyzes compost-pile telemetry and produces operational recommendations. It can read sensor data from ThingsBoard or Datacake, estimate the composting phase, and optionally send observations to a Farm Calendar service.

The analysis uses temperature, moisture, pH, pile age, material quantities, and a weather forecast. Recommendations are heuristic guidance; verify them against local conditions and expert advice before acting.

## What it does

- Exposes an HTTP API for pile records and monitoring jobs.
- Runs an analysis immediately when a monitoring job is created, then schedules it daily at 23:00.
- Calculates compost phase and suggests actions based on telemetry and weather.
- Posts ThingsBoard recommendations back to the corresponding asset.
- Can send telemetry observations to Farm Calendar and records failed submissions in the local database.

The Datacake integration currently generates recommendations in the service logs; publishing those recommendations back to Datacake is not implemented.

## System architecture

```mermaid
flowchart LR
    ThingsBoard[ThingsBoard] -->|telemetry| MoniCompost[MoniCompost]
    Datacake[Datacake] -->|telemetry| MoniCompost
    MoniCompost -->|recommendations| ThingsBoard
    MoniCompost -->|observations| FarmCalendar[Farm Calendar]
```

## Requirements

- Python 3.11 or later
- pip
- Credentials and access to any external services you intend to use
- Docker and Docker Compose (optional)

## Run locally

```bash
git clone https://github.com/fedjo/monicompost.git
cd monicompost

python -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

In Windows PowerShell, use:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the dependencies and create your local configuration:

```bash
python -m pip install -r requirements.txt
cp env.example .env
```

Edit `.env` and set the credentials and service URLs for the integrations you plan to use. The example file contains placeholders only. The default database is a SQLite file named `db.sqlite` in the working directory.

Start the API:

```bash
python run.py
```

The startup script runs database migrations and serves the API on `http://localhost:8000`. Interactive API documentation is available at `http://localhost:8000/docs`; `GET /ping` is a simple health check.

## Configuration

| Variable | Purpose |
| --- | --- |
| `DB_URL` | SQLAlchemy database URL. Defaults to `sqlite:///./db.sqlite`. |
| `THINGSBOARD_URL`, `THINGSBOARD_USERNAME`, `THINGSBOARD_PASSWORD` | ThingsBoard server and login credentials. |
| `DATACAKE_URL`, `DATACAKE_API_KEY` | Datacake GraphQL endpoint and API key. |
| `FARM_CALENDAR_URL`, `FC_USERNAME`, `FC_PASSWORD` | Farm Calendar service URL and credentials. |
| `COMPOST_OPERATION_ID` | Farm Calendar compost operation used when sending observations. |
| `WEATHER_SERVICE_URL` | Base URL for the weather forecast service. |

The ThingsBoard device IDs/telemetry keys and Datacake device names/fields are currently configured in `app/config.py`. Configure these values for your own installation before enabling monitoring.

## API overview

The service also publishes an OpenAPI specification at `/openapi.json`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/ping` | Health check. |
| `POST` | `/piles/` | Create a compost-pile record. |
| `GET` | `/thingsboard/monitor/{asset_id}` | Start immediate and daily monitoring for a ThingsBoard asset. |
| `GET` | `/thingsboard/cancel/{asset_id}` | Cancel its scheduled monitoring job. |
| `POST` | `/datacake/monitor/{workspace_id}` | Start immediate and daily monitoring for a Datacake workspace. |
| `GET` | `/datacake/cancel/{workspace_id}` | Cancel its scheduled monitoring job. |

For example, create a pile record with:

```bash
curl -X POST http://localhost:8000/piles/ \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "North pile",
    "ext_id": "pile-001",
    "start_date": "2025-01-15T00:00:00",
    "greens": 120,
    "browns": 240,
    "latitude": 40.0,
    "longitude": -3.0
  }'
```

Datacake monitoring requires a JSON body with `start_date` (Unix timestamp in milliseconds), `greens`, `browns`, `latitude`, and `longitude`. ThingsBoard monitoring reads pile metadata and sensor associations from the configured ThingsBoard asset.

**Deployment note:** API routes do not currently require authentication. Do not expose this service directly to an untrusted network; place it behind an appropriately secured gateway or restrict network access.

## Run with Docker Compose

Create and configure `.env` as described above, then run:

```bash
docker compose up --build
```

The API is available on port `8000`. Compose mounts the host `data/` directory at `/monicompost/data`; to keep the SQLite database in that mounted directory, set `DB_URL=sqlite:////monicompost/data/db.sqlite` in the container environment.

## Development

There is no automated test suite in the repository yet. A basic syntax check can be run with:

```bash
python -m compileall -q app run.py
```

Please include a description of the change and any manual or automated checks performed when opening a pull request.

## License

MoniCompost is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
