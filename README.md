# EquipmentMonitoring

English · [Українською](README.uk.md)

[![CI](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/workflows/ci.yml)

EquipmentMonitoring is a university team project for registering equipment, recording measurements, raising threshold warnings, and planning maintenance. The ASP.NET Core Web API uses PostgreSQL at runtime and provides a Swagger UI for exploring its HTTP endpoints.

## Features

- Register equipment and retrieve a list or an individual record.
- Submit measurements and retrieve their history.
- Define global and equipment-specific thresholds, inspect effective thresholds, and list or acknowledge warnings.
- Create and list maintenance plans and update their status.
- Monitor health, demonstrate backup and recovery in Docker Compose, and optionally visualize measurements in Grafana.

## Stack and architecture

The solution uses .NET 10, ASP.NET Core, EF Core 10, PostgreSQL 17.2 in Docker Compose, and xUnit. PostgreSQL tests use Testcontainers. SQLite supports selected automated tests.

| Project | Responsibility |
| --- | --- |
| [API](EquipmentMonitoring.API/) | HTTP controllers, dependency injection, health checks, OpenAPI, and Swagger UI |
| [Application](EquipmentMonitoring.Application/) | DTOs, validation, and use cases |
| [Domain](EquipmentMonitoring.Domain/) | Entities and enums |
| [Infrastructure](EquipmentMonitoring.Infrastructure/) | EF Core contexts, persistence repositories, and migrations |
| [Tests](EquipmentMonitoring.Tests/) | Unit, HTTP integration, OpenAPI, and persistence tests |

## Lab 3 · Run with Docker Compose

Use Git, Docker with Compose v2, and PowerShell for the supplied lab scripts. On Windows the course setup uses Docker Desktop with WSL 2. Run the commands from the repository root.

```powershell
git clone https://github.com/andrew-berezovskyi/EquipmentMonitoring.git
Set-Location .\EquipmentMonitoring
git switch master
Copy-Item .env.example .env
```

Fill in `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`, `API_PORT`, and `PGADMIN_PORT` in the local `.env`. Give PostgreSQL and pgAdmin separate passwords and use a valid email such as `admin@example.com` for pgAdmin.

```powershell
docker compose up -d --build
docker compose ps
```

- Swagger UI: `http://localhost:<API_PORT>/swagger/index.html`
- OpenAPI JSON: `http://localhost:<API_PORT>/openapi/v1.json`
- pgAdmin: `http://localhost:<PGADMIN_PORT>`

For pgAdmin's **Create Server** dialog, choose any local name and set the host to `db` and port to `5432`. Use the database name, username, and password from the `POSTGRES_*` settings. If a host port is busy, update its `.env` setting and run `docker compose up -d`.

The API applies PostgreSQL migrations at container startup. A migration failure stops the API. Docker builds the API, so the host needs the .NET SDK only for local builds and tests. PostgreSQL and pgAdmin data persist in `postgres_data` and `pgadmin_data`. Use `docker compose stop`, `start`, `restart`, or `down` as needed. Keep named volumes to retain data. The `-v` flag to `down` removes their contents.

Run the lab checks in this order against a disposable lab stack.

```powershell
.\scripts\lab3-functional-check.ps1
.\scripts\lab3-persistence-check.ps1
.\scripts\lab3-postgres-check.ps1
```

The first check creates `%TEMP%\equipmentmonitoring-lab3-state.json`, which the other two use. Test data and local state files are excluded from Git. See [the Lab 3 verification record](docs/lab3-docker-verification.md).

## Build and test

Install the .NET 10 SDK. Docker is needed for PostgreSQL tests.

```powershell
dotnet build EquipmentMonitoring.slnx
dotnet test EquipmentMonitoring.slnx
```

Without Docker, run `dotnet test EquipmentMonitoring.slnx --filter "Category!=PostgreSQL"`. For a local API process, set `ConnectionStrings__EquipmentDatabase` to your development PostgreSQL connection string. For the Visual Studio Development profile, start only the database with the port-mapping override.

```powershell
docker compose -f docker-compose.yaml -f docker-compose.dev.yaml up -d db
```

CI builds the solution, runs SQLite and PostgreSQL tests, builds and scans the API image, and exercises the Docker stack end to end.

## Production-style Compose configuration

Use a disposable Compose project for coursework checks. If a local development stack is already running, take it down from the same checkout using its original project name and Compose files. Omit `-v` to keep its data volumes. A stopped container still reserves its fixed name. After removing the development containers, generate local secrets and start the separate project below.

```powershell
docker compose down
./scripts/new-secrets.ps1
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml up -d --build --wait
```

The overlay uses Docker secrets, isolates PostgreSQL on the backend network, and defines service health checks and resource limits. PostgreSQL initializes credentials when it first creates its data volume. Keep existing data volumes and back up any data you need.

pgAdmin uses `PGADMIN_DEFAULT_EMAIL` and the password in `secrets/pgadmin_password.txt`; the EquipmentMonitoring server is preconfigured in this mode. Add Grafana and the optional sensor simulator with the monitoring overlay.

```powershell
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml -f docker-compose.monitoring.yaml --profile demo up -d --wait
```

Grafana listens on port 3000 by default (`GRAFANA_PORT`). Log in as `admin` with the password in `secrets/grafana_admin_password.txt`. Its provisioned equipment dashboard uses a read-only database role. The simulator sends measurements through the API.

The backup service writes to `postgres_backups` daily and retains seven days by default. To take an extra backup of your local test stack, run:

```powershell
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml exec backup /bin/sh /scripts/backup.sh --once
```

For recovery, follow [the operations guide](docs/operations.md), which covers taking the API offline, selecting and restoring a backup, and restarting the stack. See the [deployment diagram and topology](docs/deployment.md) and [architecture decisions](docs/adr/).

The end-to-end script checks availability, feature behavior, secret handling, database isolation, persistence and recovery. It restarts the stack, so run it only against a disposable test stack.

```powershell
./scripts/verify-stack.ps1 -ProjectName equipment-check
./scripts/verify-stack.ps1 -ProjectName equipment-check -ComposeFile docker-compose.yaml,docker-compose.prod.yaml,docker-compose.monitoring.yaml -Profile demo
```

## Lab 4 · Course workflow and container image

This was university team work under `ta43-2026-team-1-kpi`. EPC-35 went through Jira, Copilot-assisted implementation and testing, a pull request, review and CI, a manual merge, GHCR publication, and a Jira follow-up. The original [team repository](https://github.com/ta43-2026-team-1-kpi/EquipmentMonitoring) redirects to this repository. Follow [PR #12](https://github.com/andrew-berezovskyi/EquipmentMonitoring/pull/12), its [successful CI run](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/runs/47128118458), and the [Lab 4 report](docs/lab4-equipment-by-id.md) for the implementation and coursework record.

The CI workflow publishes the scanned image to the team namespace on successful `master` pushes. Pull requests run checks without publishing an image.

```powershell
docker pull ghcr.io/ta43-2026-team-1-kpi/equipmentmonitoring:latest
docker pull ghcr.io/ta43-2026-team-1-kpi/equipmentmonitoring:f4946b086b3a74970f95518c2eabee933d2c971d
```

## API endpoints

### EPC-4 · Equipment
- `POST /api/equipment`
- `GET /api/equipment`

### EPC-35 · Equipment by ID
- `GET /api/equipment/{id}`

### EPC-5 · Measurements
- `POST /api/equipment/{equipmentId}/measurements`
- `GET /api/equipment/{equipmentId}/measurements`

### EPC-6 · Thresholds and warnings
- `GET /api/thresholds`
- `GET /api/thresholds/{measurementType}`
- `PUT /api/thresholds/{measurementType}`
- `DELETE /api/thresholds/{measurementType}`
- `GET /api/equipment/{equipmentId}/thresholds`
- `GET /api/equipment/{equipmentId}/thresholds/effective`
- `GET /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `PUT /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `DELETE /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `GET /api/warnings`
- `GET /api/warnings/summary`
- `GET /api/warnings/{warningId}`
- `POST /api/warnings/{warningId}/acknowledge`

### EPC-7 · Maintenance plans
- `POST /api/maintenance-plans`
- `GET /api/maintenance-plans`
- `PATCH /api/maintenance-plans/{maintenancePlanId}/status`

### Health

- `GET /health/live` checks that the API process is running.
- `GET /health/ready` checks database connectivity and returns HTTP 503 if the database is unavailable.

## Troubleshooting

- For restarting containers or an unavailable Swagger UI, check `docker compose ps`, the configured host port, and `docker compose logs api` or `docker compose logs pgadmin`.
- When adding maintenance-plan tests, derive future test dates from the current time so the tests continue to exercise the intended validation rule.
