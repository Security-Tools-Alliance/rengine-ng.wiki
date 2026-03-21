# 👷 Using Secator Workers

This page describes how to manage Secator workers from the reNgine-ng UI: view their status, deploy new workers, refresh, sync configs, disable, or remove them, and run scans on a chosen worker.

Workers support two execution paths:

- **SSH execution mode**: reNgine-ng launches scans via SSH (`docker exec` in the worker container).
- **HTTPS pull-agent mode**: the worker polls reNgine-ng API and executes queued commands locally.

No Redis task queue is required for worker execution.

## 📍 Where to find Workers

Go to **Scan Engine** → **Workers**. You need permission to modify scan configurations.

---

## Workers list

![](static/usage/workers_list.png)

The list shows all registered workers with:

- **Name**: Label you gave when adding the worker.
- **SSH host**: Remote host (and optionally port).
- **API**: Whether the worker container can reach the reNgine-ng API. Updated when you run **Refresh**: reNgine-ng executes **inside the container** `wget --no-check-certificate -q -O - <health_url>` (no Redis check; certificate verification relaxed for self-signed).
- **Container**: Status of the worker container on the remote host (running/stopped/unknown), updated when you run **Refresh** or after deploy.
- **Last check**: Last time status was updated (refresh).
- **Actions**: Edit, Deploy, **Download bundle**, Sync configs, Refresh, Disable, Delete.

The **Worker** column is also shown in **Scan History**, **Subscan History**, and on the **Scan detail** page, so you can see which worker (or "Local") ran each scan or subscan.

Status updates can be pushed in real time over WebSocket when you trigger a refresh, so the table may update without reloading the page.

---

## Add and deploy a worker

Click **Add Worker** to open the form:

![](static/usage/workers_add.png)

Fill in:

- **Name**: Unique name for this worker (e.g. "Worker EU", "DMZ scanner").
- **SSH host**: Hostname or IP of the machine where the worker will run.
- **SSH port**: Usually 22.
- **SSH user**: User for SSH login.
- **Authentication**: **Private key** — path to your key file, or leave empty to use the default key generated at reNgine-ng container startup (`/home/rengine/.ssh/id_ed25519`, volume `rengine_ssh_keys`). The form shows the default public key when available. **Password** — for initial setup; you can then use **Install key** to install the default public key on the host and switch the worker to key auth.
- **Deploy path**: Absolute path on the remote host (e.g. `/opt/secator-worker`). It must have at least two path segments and must not contain shell metacharacters (`;`, `$`, backticks). reNgine-ng also creates `templates/` and `scripts/` here for config sync and the Python bridge.

Use **Check connection** to test SSH (host and credentials) before or after saving. For a worker configured with password auth, **Install key** installs the default public key on the remote host, verifies the connection with the key, then switches the worker to key auth and clears the stored password.

After saving, you are redirected to the workers list. **SECATOR_ADDONS_API_KEY** must be set on the reNgine-ng server before deploy; otherwise deployment is aborted with an error. Click **Deploy** (rocket icon) on the new worker row to deploy it on the remote host. If a step fails (e.g. docker compose), the deploy modal shows the error details so you can see why. For the full deployment flow and manual alternative, see [Deploying Secator Workers (install-worker)](install-worker).

---

## Actions

### Download bundle

In the workers list, the **Download bundle** button (download icon) gives you a **tar.gz** archive containing everything needed to deploy the worker manually on a host: docker-compose file, `.env`, optional entrypoint, pull-agent files, and a README. Use this when you prefer to set up the worker by hand (e.g. copy the bundle to the host and run docker compose) instead of using the **Deploy** action over SSH. Manual deployment steps are documented in [install-worker](install-worker) (the bundle README also points there).

### Check connection

Tests SSH connectivity to the worker host (host, port, user, and key or password). Available on the worker form and when editing a worker. Use it to verify credentials before deploying or after a change.

### Install key

For a worker using **password** authentication: installs the default reNgine-ng public key (from `/home/rengine/.ssh/id_ed25519.pub`) into the remote user’s `~/.ssh/authorized_keys`, tests the connection with the key, then switches the worker to **Private key** auth and clears the stored password. This avoids keeping a password in reNgine-ng. The button is shown on the form when authentication is set to Password.

### Sync configs

Pushes all custom workflows, scans, tasks, and profiles from reNgine-ng to the worker’s `~/.secator/templates/` (via the deploy path mount). Use this to pre-fill the worker or after adding new custom configs. reNgine-ng also syncs the required configs automatically before each remote scan.

### Refresh

Updates the worker’s status by:

- Connecting via SSH and checking if the worker container is running.
- Running **inside the container** `wget --no-check-certificate -q -O - <health_url>` to set **API** reachability (and **Last check**).

The list (or the single row) is updated, including via WebSocket if the page is open.

### Disable

Marks the worker as inactive (`is_active = False`). The worker no longer appears in the “Run on worker” dropdown when starting a scan. The remote container is **not** stopped; you can disable a worker temporarily without tearing it down.

### Delete

Fully removes the worker:

1. **On the remote host (via SSH)**:
   - Stops and removes the worker container (e.g. `docker compose down` or `docker-compose down` in the deploy path).
   - Removes the deployed files in the deploy path (e.g. `docker-compose.worker.yml`, `.env`, `templates/`, `scripts/`).
2. **In reNgine-ng**: Deletes the worker record from the database.

If SSH fails (e.g. host unreachable), the worker record is still deleted and the failure is logged; you may need to clean up the remote host manually.

---

## Running a scan on a worker

When starting a Secator scan (single domain, multiple, scheduled, or from an organization), open **Advanced config** and use the **Run on worker** dropdown:

- **Local (this server)**: Run on the reNgine-ng server (default).
- **&lt;Worker name&gt;**: Run on the selected remote worker.
  - SSH execution mode: reNgine-ng syncs configs and runs via SSH (`docker exec`).
  - Pull-agent mode: reNgine-ng enqueues run/revoke commands; the worker pulls and executes them via API.

Only **active** workers appear in the list. The list is **restricted by scope**: the scope’s **allowed workers** are defined by **Allow Local worker** (checkbox) and **Workers** (multi-select); see [Scopes](usage-scope). The dropdown shows only those options. If you do not pick a worker when starting a scan, the scope’s **default worker** is used (one allowed option → that one; two or more → the scope’s Default worker setting, or Local). On Organization or Target add (no scope), all active workers are listed.

For **subscans** (modal from Scan detail, Subdomains, or Target summary), open **Advanced config** in the subscan modal to see **Run on worker**: you can choose Local or a specific worker for that subscan. The worker used is shown in the subscan history and on the scan detail page.

---

## Stopping a scan on a worker

The **Stop scan** and **Stop subscan** buttons in the UI work for scans running on a remote worker as well as on the local server.

- SSH execution mode: reNgine-ng uses SSH and runs the revoke script in the container.
- Pull-agent mode: reNgine-ng enqueues a revoke command; the worker executes it after claim.

No shared Redis and no process kill; the same revoke semantics are preserved.

---

## Pull-agent runtime debugging

When a worker is in **HTTPS pull-agent mode**, the process can be healthy (claim/checkin OK) while the inner run command is stuck or returning errors on stderr only.

Recent pull-agent logs now include:

- claim lifecycle: empty queue heartbeat (`204`) and command claim (`200`)
- command execution lifecycle: `run_job started`, subprocess start/heartbeat/finish, `complete ok/failed`
- stderr visibility: stderr is logged even when return code is `0`
- payload snapshots: one text file per received command payload

### Where to read pull-agent logs

From the worker host:

```bash
docker compose -f docker-compose.worker.yml logs -f secator-worker
```

Look for lines such as:

- `claim received command_id=... kind=run_job`
- `run_job started ... execution_mode=...`
- `subprocess still running elapsed=...`
- `run_job stderr command_id=... output=...`
- `complete ok command_id=... ok=True`

### Payload snapshot files (one file per command)

By default, payload dumps are written to:

- `/home/secator/scripts/pull_payloads`

Each file contains:

- timestamp
- command id
- command kind (`run_job` / `revoke`)
- full JSON payload

This is useful to replay exactly what reNgine-ng sent.

### Manual replay from worker host

1. Pick a payload snapshot file in `pull_payloads/`.
2. Use the command shown in logs (`run_job invoke ... cmd=...`) or run:

```bash
/home/secator/.local/share/pipx/venvs/secator/bin/python \
  /home/secator/scripts/run_secator_job.py \
  /home/secator/scripts/job_<command_uuid>.json
```

If the command hangs, pull-agent emits a heartbeat every 30s:

- `subprocess still running elapsed=...`

---

## Runners per worker

Each scan execution is represented by one or more **runners** (workflow/scan/task). When a scan runs on a worker, the runners are linked to that worker. From the worker list you can open a **worker detail** view to see the list of runners that are (or were) running on that worker.

---

## Summary

| Action              | Effect |
|---------------------|--------|
| **Check connection** | Test SSH to the worker host (form or edit). |
| **Install key**      | (Password-auth workers) Install default public key on host, switch worker to key auth, clear password. |
| **Deploy**           | Create a new worker: SSH to host, copy compose + `.env`, create templates/scripts dirs, start container; worker appears in the list. |
| **Sync configs**     | Push all custom workflows/scans/tasks/profiles to the worker’s `~/.secator/templates/`. |
| **Refresh**          | Re-check SSH/container and API (wget inside container); list updates (including via WebSocket). |
| **Disable**          | Mark worker inactive; remote container is left running. |
| **Download bundle**  | Get a tar.gz with compose, `.env`, README, etc. to deploy the worker manually on a host. |
| **Delete**           | Stop and remove container and deployed files on the host, then remove the worker from reNgine-ng. |
| **Stop scan / Stop subscan** | Stops a running scan or subscan; for remote workers, reNgine-ng runs the script in revoke mode in the container (same Secator revoke as local). |

For installing and configuring workers (manual or automated), see [install-worker](install-worker).
