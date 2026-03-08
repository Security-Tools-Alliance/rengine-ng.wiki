# 🐛 Development mode (dev_up) and debugging

`make dev_up` starts the stack with the **development override** (`docker-compose.dev.yml`): ports are exposed on the host, step debugging (debugpy) and auto-reload are enabled. Use this for local development and debugging; do **not** use it in production.

---

## 🔌 Exposed ports (host)

All ports are bound to `127.0.0.1` on the host so only local tools can connect.

| Host port | Service   | Use |
|-----------|-----------|-----|
| **5432**  | PostgreSQL | Direct DB connection (e.g. DBeaver, psql). |
| **6432**  | PgBouncer | Optional: test behaviour through the connection pooler. |
| **6379**  | Redis     | Inspect cache/sessions (redis-cli or GUI). |
| **8000**  | Web (Daphne) | Application (e.g. http://127.0.0.1:8000). |
| **5678**  | debugpy   | Attach IDE for step debugging (see below). |
| **11434** | Ollama    | LLM API when Ollama is used. |

---

## Step debugging (debugpy)

The web process (Daphne) starts **debugpy** at ASGI load time when `UI_REMOTE_DEBUG` is set (see `web/reNgine/asgi.py`). The debugger listens on port **5678** inside the container, mapped to `127.0.0.1:5678` on the host.

### Using the provided launch configuration

The repository includes a ready-to-use attach configuration in **`.vscode/launch.json`**: **"Python: Remote Attach Web"** (host `127.0.0.1`, port `5678`, with pathMappings from `workspaceFolder/web` to `/home/rengine/rengine`). After running `make dev_up`, start this configuration from Cursor or VS Code to attach to the web process and set breakpoints in your local code.

### Security note

In dev, the container binds the debugger to `0.0.0.0:5678` so the host can attach; the host mapping remains `127.0.0.1:5678`, so the port is not exposed on the network. Do not change the host binding to expose the debugger remotely without understanding the risks.

---

## Connecting to the database (DBeaver, psql, etc.)

- **PostgreSQL direct** — Host: `127.0.0.1`, Port: **5432**. Use the credentials from the project `.env` file: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. This is the usual way to run ad-hoc queries, inspect the schema, or debug SQL.
- **PgBouncer (optional)** — Host: `127.0.0.1`, Port: **6432**. Use this if you need to test behaviour through the connection pooler (e.g. transaction mode).

---

## Redis

Port **6379** on `127.0.0.1` is available for cache and session inspection (e.g. `redis-cli`, or a Redis GUI). Credentials, if any, come from your `.env` (e.g. Redis URL used by the app).

---

## Auto-reload and logs

The dev web entrypoint (`docker/web/entrypoint-dev.sh`) runs **watchmedo** to auto-restart the app when Python files change and to run `collectstatic` when static files change. To see startup errors and restart activity, use **`make logs`** (e.g. `make logs` or follow the web container logs).

---

## Worker (Secator)

In dev, the worker uses `entrypoint-dev.sh` and **`SECATOR_DEBUG=runner,hooks`** for extra Secator logging. This helps when debugging scan tasks; full worker debugging is not covered on this page.

---

## Summary

- **Start dev stack:** `make dev_up`
- **View logs:** `make logs`
- **Stop:** `make down` (or `make dev_down`)

For other Make targets (tests, Ruff, backup, migrations), see [Make and commands](ref-make).
