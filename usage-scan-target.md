# 🎯 Scanning the Targets

Once you have added the targets, you can perform the scan on the targets. Scan can be of two types:

- [Quick Scan](#quick-scan) aka Immediate Scan

- [Schedule Scan](#schedule-scan)
    - [Periodic Scan](#periodic-scan)
    - [Clocked Scan ](#clocked-scan)

Initiating the scan in reNgine-ng is a simple and straightforward process. If you have already defined the [Targets](usage-targets) and a Secator runner (scan, workflow, or tasks), see [Secator](usage-secator) and [Secator Subscan](usage-secator-subscan). The effective scan parameters (profiles, threads, proxy, etc.) are resolved from organization → scope → target; you can **override** them in the Quick Scan or Schedule wizard for that run. See [Scan parameters](usage-scan-params).

### ⚡ Quick Scan

Quick Scan performs an immediate scan on the targets. From the targets section, click the Quick Scan icon (lightning symbol).

You will be asked to choose a Secator runner (workflow, scan, or tasks) and optionally a profile.

![](static/usage/secator_choose_runner_and_profiles.png)

Choose your preferred runner and profile, then click Next.

#### 📥 Importing Subdomains

If you have your own recon methodology for gathering subdomains, you can now import them directly into reNgine-ng.

You can paste subdomains into the **Import Subdomains** text area.

#### 🚫 Out of Scope Subdomains

If you wish to skip any subdomains, you can insert those subdomains here . reNgine-ng will not perform any scans on those subdomains.

You can paste subdomains into the **Out of Subdomains** text area.

![](static/usage/quick_scan_secator_import_subdomains.png)


### 📅 Schedule Scan

With the recent upgrade, you can schedule the scan in the future. The two types of scheduled scans are:

![](static/usage/secator_schedule.png)

#### 🔄 Periodic Scan

reNgine-ng provides the ability to periodically schedule the scan like, "I want to scan example.com every 10 minutes" or "I want to schedule the scan every 10 days".


> [!TIP]
> "Periodic scan will allow you to schedule the scan every X"
> * Minutes
> * Hours
> * Days
> * Weeks
> * Months

![](static/usage/secator_schedule_periodic.png)

#### 🕐 Clocked Scan

Clocked scan are different than Periodic Scan. In clocked scan, you can schedule the scan at a specific time. Like, "I want to schedule the scan at 3 pm 26th August 2021."

> [!WARNING]
> **Clocked Scan are one time task.**

![](static/usage/secator_schedule_clocked.png)

#### ⚙️ How scheduling works (for operators)

Scheduled scans are triggered by a **CRON job** inside the **web** container. The job runs **every minute** and executes the Django command `run_scheduled_scans`, which processes due schedules (where `enabled=True` and `next_run <= now`). Scheduling is **not** driven by Celery beat.

**Expected crontab line** (inside the web container):

```cron
* * * * * /home/rengine/run_scheduled_scans.sh   # run_scheduled_scans
```

**Useful commands** (replace `rengine-web-1` with your web container name; get it with `docker ps`):

| Action | Command |
|--------|---------|
| List crontab | `docker exec rengine-web-1 crontab -l` |
| View wrapper script | `docker exec rengine-web-1 cat /home/rengine/run_scheduled_scans.sh` |
| Ensure cron is installed | `docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py ensure_scheduled_scans_cron` |
| Run due schedules (manual) | `docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py run_scheduled_scans` |
| Dry-run (list what would run) | `docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py run_scheduled_scans --dry-run` |

The wrapper script `run_scheduled_scans.sh` runs `manage.py run_scheduled_scans` from the app directory. The cron line is installed at container startup (entrypoint) or when you create your first schedule from the UI. If schedules do not run, see [Scheduled scans not running](Support#scheduled-scans-not-running) in the Support guide.

> [!TIP]
> **Periodic "Months"**: The **Months** frequency is implemented as **30-day intervals** (e.g. "every 2 months" = every 60 days), not calendar months. For runs on a specific calendar day (e.g. first of each month), use a one-off (clocked) schedule instead.

### 📊 Scan Status

reNgine-ng has 5 different scan statuses for **scan history** (per target):

> [!TIP]
>  "Scan Status"
> * **Successful**: The target is successfully scanned.
> * **Scanning**: The target is being currently scanned.
> * **Pending**: The target is currently on pending mode. reNgine-ng can scans targets in parallel, suppose when there are more than 4 targets being scanned at a time, the 5th target goes into pending mode. Once the scan is completed, the 5th scan automatically goes into **Scanning** mode.
> * **Aborted**: The scan has been force stopped by the user.
> * **Failed**: The scan has been failed.

In **Scan Activity** (subscans / tasks), a task can also show **Skipped** when it was not run (e.g. target type not compatible with that task). This does not affect the overall scan status above.

### 📜 Scan history and subscan history (list pages)

On **Scan History** and **Subscan History**, the DataTable supports the same style of **multi-select filters** as before, plus **Filter by Scope**: restrict rows to scans whose target is attached to one of the selected scopes. Filter dropdown values are loaded from `scanHistoryFilterChoices` (including **scopes**). Each scan row’s summary also shows **IP address counts** (total distinct IPs and **alive** count for that scan), aligned with the scan detail **IP Addresses** tab. The **Scan type** column uses a single consistent label for Secator workflows/scans (and legacy engines where applicable).

### 📊 Major scan result tabs (detail page)

From **Scan History**, open a scan to review findings. Dedicated wiki pages describe each main table, UI actions, and APIs:

| Tab / area | Doc |
|------------|-----|
| **Subdomains** | [Subdomains (scan results)](usage-subdomains) |
| **Endpoints** (dropdown: All + GF shortcuts when applicable) | [Endpoints (scan results)](usage-endpoints) |
| **Vulnerabilities** (tab appears when the scan has at least one finding) | [Vulnerabilities (scan results)](usage-vulnerabilities) |
| **IP Addresses** | [IP addresses (scan results)](usage-ip-addresses) |
