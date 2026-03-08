# 🏊 PgBouncer – Connection pooler for PostgreSQL

reNgine-ng includes **PgBouncer** by default to pool database connections between the web application and PostgreSQL. You can disable or tune it; this page describes the benefits, how it works, and how to configure it.

## ❓ Why use PgBouncer?

* **Limit open connections to PostgreSQL**  
  Each Uvicorn worker and each background thread (e.g. Secator sync, deploy, scan launch) can open its own DB connection. Under load, the total number of connections can approach or exceed PostgreSQL’s `max_connections` (often 100). PgBouncer keeps a **fixed pool** of real connections to Postgres and multiplexes many client connections over that pool.

* **Transaction pooling (default in reNgine-ng)**  
  In **transaction mode**, a client uses a backend connection only for the duration of a transaction. When the transaction ends (commit/rollback), the connection is returned to the pool. Many “logical” clients (Django + threads) can share a small number of real connections, which avoids connection exhaustion and reduces connection churn.

* **Better behaviour under load**  
  Traffic spikes (many concurrent scans, API calls, Secator hooks) no longer risk saturating PostgreSQL connections. PgBouncer queues and reuses connections instead of opening new ones for every request.

For more background and production tips (Django + PgBouncer), see:

* [Django documentation – PostgreSQL notes](https://docs.djangoproject.com/en/stable/ref/databases/#postgresql-notes) (persistent connections with ASGI, server-side cursors, connection health checks).
* [Django + PgBouncer in production: pitfalls and fixes](https://dev.to/artemooon/django-pgbouncer-in-production-pitfalls-fixes-and-survival-tricks-3jib) (migrations, server-side cursors, fallback).
* [PgBouncer official documentation](https://www.pgbouncer.org/).

## How reNgine-ng uses PgBouncer

* The **web** application connects to **PgBouncer** (e.g. `POSTGRES_HOST=pgbouncer`, `POSTGRES_PORT=6432`), not directly to the `db` container.
* PgBouncer connects to **PostgreSQL** (`db`) with a limited pool (e.g. `default_pool_size=30`, `max_client_conn=200`).
* **Migrations** always run against PostgreSQL directly (`POSTGRES_DIRECT_HOST=db`, `POSTGRES_DIRECT_PORT=5432`) to avoid transaction-pool limitations (e.g. `CREATE INDEX CONCURRENTLY`, long DDL). The entrypoint and `make migrate` use these variables automatically when PgBouncer is enabled.
* If PgBouncer is unreachable at startup, Django **falls back** to the direct host/port (`POSTGRES_DIRECT_HOST` / `POSTGRES_DIRECT_PORT`) so the app can still start.

When `USE_PGBOUNCER=1` (default), Django enables:

* **CONN_HEALTH_CHECKS** – reuses connections only when they are still valid.
* **DISABLE_SERVER_SIDE_CURSORS** – required with PgBouncer in transaction mode so that `QuerySet.iterator()` and similar do not break when the connection is released after each transaction.

## Configuration (.env)

| Variable | Description | Default |
|----------|-------------|---------|
| **USE_PGBOUNCER** | Set to `1` when the app connects via PgBouncer. Enables Django options above and uses direct DB for migrations. | `1` |
| **POSTGRES_HOST** | When using PgBouncer: `pgbouncer` (or your pooler host). Otherwise: `db`. | `db` |
| **POSTGRES_PORT** | When using PgBouncer: `6432`. Otherwise: `5432`. | `5432` |
| **POSTGRES_DIRECT_HOST** | PostgreSQL host used for migrations and fallback when PgBouncer is down. | `db` |
| **POSTGRES_DIRECT_PORT** | PostgreSQL port for migrations and fallback. | `5432` |

Optional PgBouncer tuning (see [edoburu/pgbouncer](https://hub.docker.com/r/edoburu/pgbouncer)):

| Variable | Description | Default |
|----------|-------------|---------|
| **PGBOUNCER_LISTEN_PORT** | Port PgBouncer listens on. | `6432` |
| **PGBOUNCER_POOL_MODE** | `transaction` (recommended), `session`, or `statement`. | `transaction` |
| **PGBOUNCER_MAX_CLIENT_CONN** | Max client connections to PgBouncer. | `200` |
| **PGBOUNCER_DEFAULT_POOL_SIZE** | Real connections to PostgreSQL per user/database. | `30` |
| **PGBOUNCER_SERVER_RESET_QUERY** | Run when a connection is returned to the pool. | `DISCARD ALL` |

## Enabling or disabling PgBouncer

* **Use PgBouncer (default)**  
  In `.env`: `USE_PGBOUNCER=1`, `POSTGRES_HOST=pgbouncer`, `POSTGRES_PORT=6432`. The stack starts the `pgbouncer` service; the web app and migrations use the behaviour described above.

* **Connect directly to PostgreSQL**  
  In `.env`: `USE_PGBOUNCER=0`, `POSTGRES_HOST=db`, `POSTGRES_PORT=5432`. The app talks to the `db` container directly; the PgBouncer container may still run but is unused.

## Related documentation

* [Quick Install](install-quick) – sample `.env` and database variables.
* [Remote / managed database](install-remotedb) – using an external PostgreSQL; you can put PgBouncer in front of it if needed.
* [Secator (Scan Engine)](usage-secator) – scan execution and profiles (unrelated to DB pooling, but relevant under load).
