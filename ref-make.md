# ⚙️ Make and commands (developer reference)

Reference of **Make targets** commonly used when developing reNgine-ng. Run `make help` from the repository root for the full list. For contribution workflow (Ruff, pre-commit), see the repository [CONTRIBUTING.md](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CONTRIBUTING.md) and the wiki [Contributing](Contributing).

---

## 🧪 Tests

| Target | Description |
|--------|-------------|
| `make test` | Run all unit tests. Options: `KEEPDB=1`, `VERBOSITY=1\|2\|3`. |
| `make test-app APPS=app1,app2` | Run tests for specific app(s). Example: `make test-app APPS=api,startScan`. |
| `make test-verbose` | Run all tests with `VERBOSITY=2`. |
| `make test-app-verbose APPS=...` | Run tests for app(s) with verbose output. |

Use `KEEPDB=1` when the schema has not changed to speed up test runs. For test conventions (BaseTestCase, TestDataGenerator, anonymisation), see the rule `rengine-ng-tests` and the wiki [Developer guide](dev-guide).

---

## Code quality (Ruff)

| Target | Description |
|--------|-------------|
| `make ruff-format` | Format code (config in `docker/web/pyproject.toml`). |
| `make ruff-check` | Lint without modifying files. |
| `make ruff-fix` | Auto-fix lint issues. |
| `make ruff-unsafe-fix` | Apply unsafe fixes. |

Ruff configuration is in `docker/web/pyproject.toml`. See [CONTRIBUTING.md](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CONTRIBUTING.md) for pre-commit and CI.

---

## Database backup and restore

| Target | Description |
|--------|-------------|
| `make db-backup` | Create a timestamped backup in `backup/`. |
| `make db-list` | List available backups in `backup/`. |
| `make db-restore` | Restore interactively (choose by number). |
| `make db-restore BACKUP=name` | Restore from backup `name` (without `.tar.gz`). |

Full details (prerequisites, sudo, volume path): [Backup-Restore](Backup-Restore).

---

## Development environment

`make dev_up` starts the stack with the development configuration: ports are exposed on the host (PostgreSQL 5432, debugpy 5678, Redis 6379, etc.), the web app runs with auto-reload, and you can attach a debugger (port 5678) or connect tools such as DBeaver to the database (`127.0.0.1:5432`). For details (ports, step debug, DBeaver, Redis), see [Development mode (dev_up) and debugging](ref-dev-up).

| Target | Description |
|--------|-------------|
| `make dev_up` | Start services with development configuration. |
| `make dev_down` | Same as `make down`: stop and remove containers. |
| `make down` | Stop and remove containers. |
| `make logs` | Tail container logs (e.g. for debugging). |

---

## Migrations

| Target | Description |
|--------|-------------|
| `make makemigrations` | Create Django migrations. |
| `make migrate` | Apply migrations. |

Both use a **direct** PostgreSQL connection (not via PgBouncer) to avoid transaction-pool issues. See [PgBouncer (DB pooler)](install-pgbouncer) if you need to adjust connection settings.

---

## Secator

| Target | Description |
|--------|-------------|
| `make secator-init` | Initialize Secator: generate API key (if missing) and load all components (tasks, profiles, workflows, scans). |
| `make secator-key` | Generate or show Secator API key only. Use `poetry run python3 manage.py generate_secator_api_key --recreate --show-key` in the web container to regenerate. |
| `make secator-load` | Load Secator components (tasks, profiles, workflows, scans) via `load_secator_all`. **Built-in** definitions come from the Secator package and from ship-time YAML under `web/config/` (profiles, workflows, scans). **Custom** profiles, workflows, and scans are created in the **Scan Engine** UI, not by a separate filesystem “custom” import—CLI `--custom-only` flags on individual load commands are a no-op (they only print that custom entities are UI-managed). Run after editing ship YAML or upgrading the Secator package. |
| `make secator-check` | Check Secator configuration and status (validates API key and setup). |
| `make secator-health` | Test the Secator findings API health. Uses `SECATOR_ADDONS_API_KEY` from `.env`. Override the URL with `SECATOR_HEALTH_URL=https://your-rengine.example.com/api/secator/health/`. |

These targets require the web container to be running. The API key is stored in `.env` as `SECATOR_ADDONS_API_KEY`.

---

## Update check

| Target | Description |
|--------|-------------|
| `make update-check` | Run the centralized update check (compares current version with latest release). Uses the same logic as `scripts/update.sh` for version comparison. |

---

## Other

- **`make help`** — List all targets and options.
- **`make up`** — Start production-style stack.
- **`make build`** — Build Docker images (use `GPU=1` for GPU support).
