# 👷 Deploying Secator Workers (Remote: SSH and Pull-Agent)

This guide explains how to deploy Secator workers on remote machines (VPS, internal networks) so reNgine-ng can run scans on them. Workers can operate in:

- **SSH execution mode**: reNgine-ng connects via SSH to deploy, sync custom configs to `~/.secator/templates/`, and run scans via `docker exec`.
- **HTTPS pull-agent mode**: the worker polls reNgine-ng for queued commands and executes them locally (no inbound SSH required for scan execution).

No Redis task queue is required for worker execution in either mode.

## 📋 Overview

- **reNgine-ng** runs the web UI, API, and database; it does not use Redis for worker task distribution.
- **Secator workers** run in Docker on remote hosts.
- In **SSH mode**, reNgine-ng drives execution via SSH.
- In **pull-agent mode**, the worker calls reNgine-ng API and pulls jobs (run/revoke) over HTTPS.

![](static/worker/install-architecture.png)

**Use cases:**

- Multi-location scanning (workers on VPS in different regions)
- Internal network scanning (worker on a host inside your network, outbound-only to reNgine-ng)
- Horizontal scaling (multiple workers; reNgine-ng chooses one per scan via UI or API)

Stopping a scan or subscan that is running on a worker is supported: reNgine-ng runs the same revoke mechanism in the container via the script (no process kill).

## Prerequisites

On the **reNgine-ng server** (for UI-based deploy):

- **`SECATOR_ADDONS_API_KEY` is required**: It must be set in the main `.env` (or in Django settings) before deploying a worker from the UI. If it is missing or still set to the default placeholder (`your-generated-api-key-here`), deployment is **aborted** with a clear error message. Generate a key with: `docker exec rengine-web-1 poetry run python3 manage.py generate_secator_api_key --recreate --show-key`
- **Default SSH key**: At container startup, the web service generates an Ed25519 key in `/home/rengine/.ssh` (Docker volume `rengine_ssh_keys`). When adding a worker with **Private key** authentication, you can leave the key path empty to use this default key. The worker form shows the default public key (read-only) when available, and offers **Check connection** and **Install key** (see below).

On the **remote machine** where the worker will run:

- **Docker** installed
- **Docker Compose** (v2 plugin: `docker compose`) or legacy **docker-compose** (standalone). reNgine-ng's automated deploy will try both: first `docker compose`, then `docker-compose`, and use whichever is available.
- Network access **from the worker container** to reNgine-ng API (e.g. 443 or 8000).
- No Redis required.
- Inbound SSH is required only for SSH-driven deployment/operations.
- In pull-agent execution mode, scan execution itself is outbound-only from the worker to reNgine-ng.

## Deployment options

You can deploy a worker in two ways:

1. **From the reNgine-ng UI** (recommended): Scan Engine → Workers → **Add Worker**. Fill in the form (name, SSH host, port, user, key or password, deploy path) and save. The worker appears in the list. Click **Deploy** on that row to have reNgine-ng copy the compose file and generated `.env` to the remote host and start the container via SSH. The `.env` will have broker/backend empty (SSH mode).
2. **Manually**: download the worker **tar.gz bundle** from the workers list, extract it on the remote host, configure `.env`, then start the stack yourself (see [Manual deployment](#manual-deployment) below).

---

## Deploy from reNgine-ng UI

1. In reNgine-ng, go to **Scan Engine** → **Workers**.

![](static/worker/install-ui-workers-menu.png)

2. Click **Add Worker**.

![](static/worker/install-ui-deploy-button.png)

3. Fill in the form:
   - **Name**: Label for this worker (e.g. "Worker EU", "Internal DMZ").
   - **SSH host**: Hostname or IP of the remote machine.
   - **SSH port**: Usually 22.
   - **SSH user**: User used to connect via SSH.
   - **Authentication**: **Private key** — path to your key file, or leave empty to use the default key generated at container startup (`/home/rengine/.ssh/id_ed25519`). The form displays the default public key when available. **Password** — use for initial setup; you can then use **Install key** to deploy the default public key on the host and switch the worker to key auth.
   - **Deploy path**: Absolute path on the remote host where the compose file and `.env` will be placed (e.g. `/opt/secator-worker`). It must have at least two path segments (e.g. `/opt/worker`); paths like `/` or `/var` are rejected. It must not contain shell metacharacters (e.g. `;`, `$`, backticks). reNgine-ng will also create `templates/` and `scripts/` under this path (for custom configs and the Python bridge).
   - **Check connection**: Tests SSH connectivity (host and credentials) before or after saving.
   - **Install key** (when auth is Password): Installs the default public key in the remote user’s `~/.ssh/authorized_keys`, tests the connection with the key, then switches the worker to key auth and clears the stored password.

![](static/worker/install-ui-deploy-form.png)

4. Submit. The worker is created and you are redirected to the workers list.

5. On the workers list, click **Deploy** (rocket icon) on the new worker row. reNgine-ng will:
   - Validate the deploy path and check that `SECATOR_ADDONS_API_KEY` is set and not the default placeholder; if not, deployment is aborted with an error.
   - Connect via SSH and check that Docker (and `docker compose` or `docker-compose`) is available.
   - Generate a `.env` from your reNgine-ng settings (API URL, API key; broker/backend left empty).
   - Copy `docker-compose.worker.yml` and the `.env` to the deploy path.
   - Create `templates/` and `scripts/` subdirs.
   - Run `docker compose -f docker-compose.worker.yml up -d` (or `docker-compose`), depending on what is installed on the remote host.

6. After deploy success, use **Refresh** to verify API reachability. reNgine-ng runs **inside the container**: `wget --no-check-certificate -q -O - <health_url>`. The **API** column and **Last check** are updated (no Redis; SSH mode).

![](static/worker/install-ui-deploy-success.png)

---

## Manual deployment (bundle tar.gz)

If you prefer to deploy without the UI (e.g. no SSH from reNgine-ng to the host):

### Step 1: Download and copy the bundle

From **Workers** list, click **Download bundle**. You get a `worker-*.tar.gz` archive containing compose, `.env`, scripts, optional pull-agent files, templates, and README.

Copy it to the remote machine, then extract:

```bash
scp worker-*.tar.gz user@remote-machine:~/
ssh user@remote-machine "mkdir -p /opt/secator-worker && tar -xzf ~/worker-*.tar.gz -C /opt/secator-worker"
```

### Step 2: Configure `.env` on the remote machine

Edit `/opt/secator-worker/.env` (or your deploy path). **Redis is not used** for worker execution.

```bash
# Redis – NOT used in SSH mode; leave empty or commented
# SECATOR_CELERY_BROKER_URL=
# SECATOR_CELERY_RESULT_BACKEND=

# reNgine-ng API (required for hooks and health check)
SECATOR_ADDONS_API_ENABLED=true
SECATOR_ADDONS_API_URL=https://your-rengine-server/api/secator
SECATOR_ADDONS_API_KEY=your-api-key-from-rengine
SECATOR_ADDONS_API_FORCE_SSL=false
```

Get the API key from your reNgine-ng server `.env` (`SECATOR_ADDONS_API_KEY`) or generate it with:

```bash
docker exec rengine-web-1 poetry run python3 manage.py generate_secator_api_key --recreate --show-key
```

### Step 3: Start the worker

On the remote machine, from the extraction directory (example: `/opt/secator-worker`):

Try **Docker Compose v2** first:

```bash
docker compose -f docker-compose.worker.yml up -d
```

If that is not available, use the legacy standalone binary:

```bash
docker-compose -f docker-compose.worker.yml up -d
```

### Step 4: Verify

Check that the container is running. Then:

- In SSH mode, reNgine-ng executes scans via SSH (`docker exec` with a Python script).
- In pull-agent mode, the worker polls the API and executes queued run/revoke commands.

To verify reachability from reNgine-ng, use **Refresh** in the workers list (API health probe from inside the container).

```bash
# With Docker Compose v2
docker compose -f docker-compose.worker.yml logs -f

# Or with legacy docker-compose
docker-compose -f docker-compose.worker.yml logs -f
```

![](static/worker/install-verify-logs.png)

---

## Custom configs (templates)

Custom workflows, scans, tasks, and profiles must be on the worker in `~/.secator/templates/` (subdirs `workflows/`, `scans/`, `tasks/`, `profiles/`). Secator loads them via `CONFIG.dirs.templates`.

- reNgine-ng syncs the required custom configs **before each remote scan** to the deploy path (e.g. `deploy_path/templates/`), which is mounted in the container as `~/.secator/templates/`.
- You can also use **Sync configs** in the worker UI to push all custom configs at once.

---

## Environment variables (worker `.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `SECATOR_CELERY_BROKER_URL` | Not used (SSH mode). Leave empty. | — |
| `SECATOR_CELERY_RESULT_BACKEND` | Not used (SSH mode). Leave empty. | — |
| `SECATOR_ADDONS_API_ENABLED` | Enable API addon | `true` |
| `SECATOR_ADDONS_API_URL` | reNgine-ng API base (include `/api/secator`) | `https://rengine.example.com/api/secator` |
| `SECATOR_ADDONS_API_KEY` | System API key from reNgine-ng | From main `.env` |
| `SECATOR_ADDONS_API_FORCE_SSL` | Force HTTPS for API | `false` |
| `SECATOR_WORKER_CONTAINER_NAME` | Optional container name (when running multiple workers on same host) | `secator-worker` (default) |
| `RENGINE_PULL_AGENT_ENABLED` | Enable pull-agent execution mode | `true` / `false` |
| `RENGINE_WORKER_ID` | Worker ID used by pull-agent API calls | numeric id |
| `RENGINE_WORKER_PULL_TOKEN` | Pull-agent bearer token | generated by reNgine-ng |
| `RENGINE_PULL_API_BASE_URL` | reNgine API base URL for pull endpoints | `https://rengine.example.com/api` |
| `RENGINE_PULL_SSL_VERIFY` | Verify TLS certificate for pull-agent HTTP calls | `true` / `false` |
| `RENGINE_PULL_POLL_INTERVAL` | Poll interval (seconds) between claim loops | `5` |
| `RENGINE_PULL_TIMEOUT` | HTTP timeout per request (seconds) | `120` |
| `RENGINE_PULL_MAX_CONSECUTIVE_FAILURES` | Max consecutive pull failures before agent exits | `12` |
| `RENGINE_PULL_FAILURE_BACKOFF_MAX_DELAY` | Backoff cap for claim failures (seconds) | `300` |
| `RENGINE_PULL_JOB_TIMEOUT` | Max run_job subprocess runtime (seconds) | `86400` |
| `RENGINE_PULL_REVOKE_WAIT_SECONDS` | Max revoke subprocess runtime (seconds) | `90` |
| `RENGINE_PULL_AGENT_LOG_LEVEL` | Pull-agent logger level | `INFO` |
| `RENGINE_PULL_AGENT_LOG_FILE` | Pull-agent dedicated log file path | `/home/secator/scripts/rengine_pull_agent.log` |
| `RENGINE_PULL_DEBUG_PAYLOADS_DIR` | Directory where one payload snapshot file is written per claimed command | `/home/secator/scripts/pull_payloads` |

---

## Security notes

- Restrict Redis and API access (firewall, auth) as needed.
- Prefer HTTPS for `SECATOR_ADDONS_API_URL` in production.
- Store the API key securely; rotate it periodically.
- For UI-based deploy, SSH keys are preferred over passwords. Using the default key (empty path) avoids storing a key path; the key is generated at startup and stored in the `rengine_ssh_keys` volume (`/home/rengine/.ssh` in the web container).
- **Tunnel mode (API access via SSH reverse tunnel)**: When the worker uses tunnel mode, the reverse tunnel binds to `0.0.0.0:port` on the worker host, so the port is reachable on all interfaces. Use **restrictive firewall rules** on that port (e.g. allow only from the Docker bridge or localhost) so that only the worker container or trusted hosts can connect. API access is protected by TLS and API key; the firewall limits who can attempt connections.

---

## Troubleshooting

- **Deployment aborted: SECATOR_ADDONS_API_KEY is missing or not configured**: Set `SECATOR_ADDONS_API_KEY` in the reNgine-ng server `.env` (or Django settings) to a valid key before deploying. Generate one with `docker exec rengine-web-1 poetry run python3 manage.py generate_secator_api_key --recreate --show-key`. Do not leave it empty or set to the default placeholder.
- **Invalid deploy path**: The deploy path must be an absolute path with at least two segments (e.g. `/opt/secator-worker`). Paths like `/`, `/var`, or paths containing shell metacharacters (`;`, `$`, backticks, etc.) are rejected. Use a path such as `/opt/worker` or `/home/user/secator-worker`.
- **Worker API unreachable after Refresh**: Ensure the container can reach reNgine-ng. From the host: `docker exec <container_name> wget --no-check-certificate -q -O - https://your-rengine/api/secator/health/`. Check API settings in `.env`.
- **Deploy or restart failure with generic message**: The deploy and restart modals now show normalized error details (e.g. docker compose output) when a step fails. Check the log in the modal for the exact reason (e.g. port in use, image pull failure).
- **Scan not starting on worker**: Check reNgine-ng logs for SSH or `docker exec` errors. Use **Sync configs** so the worker has the required custom templates.
- **`docker compose` or `docker-compose` not found**: Install Docker Compose v2 plugin or the standalone `docker-compose` binary on the remote host; reNgine-ng's deploy tries both automatically.
- **Pull-agent keeps exiting**: check `RENGINE_WORKER_ID`, `RENGINE_WORKER_PULL_TOKEN`, and `RENGINE_PULL_API_BASE_URL`. Persistent 401/403 or repeated HTTP/JSON failures will eventually stop the pull-agent loop. The container keeps `secator` alive, but pull execution is disabled until config is fixed and process restarted.
- **Pull-agent claims commands but “nothing happens”**:
  - confirm claim/checkin are present in proxy logs (`/pull/claim/`, `/pull/checkin/`)
  - read worker logs and search for:
    - `run_job started ...`
    - `subprocess starting ...`
    - `subprocess still running ...` (heartbeat every 30s)
    - `run_job stderr ...` (stderr logged even when rc=0)
    - `complete ok ...`
  - inspect payload snapshot files in `RENGINE_PULL_DEBUG_PAYLOADS_DIR` (default `/home/secator/scripts/pull_payloads`)
  - replay manually with the logged `run_job invoke ... cmd=...` command to isolate Secator-side behavior

---

## Additional worker configuration

### Secator installed with pipx (worker container Python)

If Secator is installed via **pipx** inside the worker container, the system `python` may not see the `secator` module. Configure reNgine-ng so the runner uses the pipx venv Python:

```bash
SECATOR_WORKER_CONTAINER_PYTHON=/root/.local/share/pipx/venvs/secator/bin/python
```

Adjust the path if the container user is not root (for example: `~/.local/share/pipx/venvs/secator/bin/python` for a non-root user).

### Container path differs from host

If the path where scripts are visible **inside the container** is different from the deploy path on the host (for example: host `/home/rengine/secator-worker` is `/home/secator/secator-worker` inside the container), set:

```bash
SECATOR_WORKER_CONTAINER_SCRIPT_BASE=/home/secator/secator-worker
```

Scripts are still uploaded to `deploy_path/scripts/` on the host; the command run via `docker exec` uses `SECATOR_WORKER_CONTAINER_SCRIPT_BASE/scripts/` so the container can find the files.

### Tunnel mode details

When the worker uses **SSH tunnel** to reach the API, the tunnel client process runs inside the **reNgine-ng web container** and starts a reverse tunnel (e.g. `ssh -R 0.0.0.0:port:target_host:443`).

You must ensure `sshd_config` on the tunnel target host allows binding to `0.0.0.0` (set `GatewayPorts yes`).

Set `RENGINE_TUNNEL_TARGET_HOST` on the reNgine-ng side to control where the tunnel forwards:

- **Docker deployment**: nginx runs in the `proxy` container. Use `RENGINE_TUNNEL_TARGET_HOST=proxy` (default).
- **Bare metal / single host**: nginx listens on localhost. Use `RENGINE_TUNNEL_TARGET_HOST=localhost`.

---

## Maintenance

These commands operate on the remote host where the worker is deployed:

- **Update image**

```bash
docker-compose -f docker-compose.worker.yml pull && docker-compose -f docker-compose.worker.yml up -d
```

- **Logs**

```bash
docker-compose -f docker-compose.worker.yml logs -f
```

- **Read pull-agent dedicated log file**

```bash
docker exec -it <worker_container_name> sh -lc 'tail -f /home/secator/scripts/rengine_pull_agent.log'
```

- **Inspect payload snapshots**

```bash
docker exec -it <worker_container_name> sh -lc 'ls -lah /home/secator/scripts/pull_payloads'
docker exec -it <worker_container_name> sh -lc 'sed -n "1,200p" /home/secator/scripts/pull_payloads/<file>.txt'
```

- **Stop**

```bash
docker-compose -f docker-compose.worker.yml down
```

---

## Support

- GitHub issues: https://github.com/Security-Tools-Alliance/rengine-ng/issues
- Wiki: https://github.com/Security-Tools-Alliance/rengine-ng/wiki
