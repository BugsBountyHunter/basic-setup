# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A local development infrastructure stack defined entirely in `docker-compose.yml`. There is no application code, build step, or test suite. Changes are almost always edits to `docker-compose.yml`, `.env.example`, or `README.md`, and they must stay consistent with each other.

## Commands

```bash
cp .env.example .env                         # first-time setup
docker compose config -q                     # validate compose syntax after any edit (the closest thing to a test)
docker compose up -d                         # default services
docker compose --profile pg-extra up -d      # also start Postgres 15 and 17
docker compose ps                            # status; healthchecked services show (healthy)
docker compose logs -f <service>
docker compose up -d <service>               # apply a changed service definition
```

## Architecture and conventions

- **Service layout:** each service in `docker-compose.yml` has a comment banner (connection string, GUI URL, CLI command, purpose). Keep the banner updated when changing ports, credentials, or images.
- **Shared defaults:** every service uses the `x-logging: &default-logging` anchor (json-file, 10m × 3) and an explicit `mem_limit`. New services should do the same. Memory caps are deliberate: Mongo's WiredTiger cache is pinned to 0.25 GB and Redis runs with `maxmemory 256mb` + `allkeys-lru`.
- **Healthchecks:** they share one shape (30s interval, 5s timeout, 5 retries, 30s start_period, 5s start_interval). Use `$$VAR` inside healthcheck/command strings so the variable expands inside the container, not at compose-parse time.
- **Postgres versions:**
  - `postgres16` runs by default on host port 5432 (DB `app_db`), using the `POSTGRES_*` vars.
  - `postgres15` (port 5431, `app_db_15`) and `postgres17` (port 5433, `app_db_17`) are behind the `pg-extra` profile and use their own `POSTGRES15_*` / `POSTGRES17_*` vars, which are not listed in `.env.example`.
  - pgAdmin and Adminer depend on the optional ones with `required: false`, so they still start without the profile.
- **Config via `.env`:** variables are read as `${VAR:-default}`. Defaults in the compose file are weak dev values; `.env.example` uses `change_me` placeholders.

## Gotchas

- **The README is out of date in places.**
  - It calls the default Postgres service/container `postgres` (for example `docker exec postgres …` and the pgAdmin/Adminer host `postgres`). The real name is `postgres16`.
  - Its `.env` sample shows the old dev credentials instead of `.env.example`'s placeholders.
  - Trust `docker-compose.yml`.
- **RabbitMQ credentials are hardcoded** (`admin` / `password`) in the compose file and don't come from `.env`.
- **`MONGO_EXPRESS_URL` embeds the Mongo credentials** (`mongo:mongo`). Changing `MONGO_INITDB_ROOT_*` without updating it breaks mongo-express. Redis Commander takes its password from `REDIS_PASSWORD` through `REDIS_HOSTS`.
- **Init-time env vars only apply when a volume is empty.** This covers the Postgres `POSTGRES_*`, Mongo `MONGO_INITDB_*` and InfluxDB `DOCKER_INFLUXDB_INIT_*` variables. Changing them in `.env` later has no effect until that service's volume is removed. `docker compose down -v` deletes all data, so confirm before running it.
- **JMeter idles** (`tail -f /dev/null`). Tests run through `docker exec jmeter jmeter -n -t /tests/<plan>.jmx -l /results/<out>.jtl`, with plans and results in the `jmeter_tests` / `jmeter_results` volumes. In Grafana, the InfluxDB datasource URL is `http://influxdb:8086` (the in-network hostname).
