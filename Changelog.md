# 📝 Wiki documentation changelog

This page lists changes to the **rengine-ng wiki documentation** (structure, pages, and content). For product changes see the main repository [CHANGELOG](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CHANGELOG.md).

---

### 📝 2026-03-23 – Sync with rengine-ng commits (IP tables, discovery APIs, Secator source, vulnerabilities UI)

Aligned with the latest five commits on the integration branch (short hashes `984ffeb`, `0c02580`, `1eead30`, `c3d4cd9`, `9477662`):

- **[ref-api-reference](ref-api-reference)**: Documented `GET`/`POST` `tools/cidr_discovery/` and `GET`/`POST` `tools/ping_hosts_v2/` (Secator fping + PTR for the Add Target IP/CIDR flow); `POST` `action/target/unlink_ips/`; advanced search `context=ips` alongside subdomains, endpoints, vulnerabilities.
- **[usage-ip-addresses](usage-ip-addresses)**: Target-level IP unlink vs scan-only unlink; **Build filter** / advanced search for the IP DataTable; shared tab between scan detail and target summary.
- **[usage-vulnerabilities](usage-vulnerabilities)**: Open/closed status toggle and cleaner action wiring (session-authenticated toggle URL).
- **[usage-targets](usage-targets)**: Note linking DNS discovery / alive check to the tool API routes above.
- **[dev-concepts-3.0](dev-concepts-3.0)**: Secator **source** extraction merged consistently in repositories when ingesting findings.

---

### 📝 2026-03 – Wiki documentation (Secator integration, workers, API, scan results)

#### Scan history, targets metrics, scope filters, CLI profiles

Aligned with commits **profiles** (`load_profiles` / `load_scans` / `load_workflows`: `--custom-only` = UI-managed custom; ship YAML + Secator = built-in), **scan** (scan history DataTable IP total/alive, unified scan engine label), **targets** (target list IP metrics, `filter_scope` on scan & subscan history, `scanHistoryFilterChoices.scopes`).

Wiki updates: [ref-datatables-api-filters](ref-datatables-api-filters) (`filter_scope`, `scopes` in filter choices, source paths `filters.py` / `table_config.py`); [ref-api-reference](ref-api-reference) (`scanHistoryFilterChoices` payload); [ref-make](ref-make) (`secator-load` wording); [usage-scan-target](usage-scan-target) (history tables + IP counts); [usage-targets](usage-targets) (target list filters + IP metrics); [usage-secator](usage-secator) (built-in vs custom / CLI); [usage-ip-addresses](usage-ip-addresses) (`sync_ip_alive_from_http`).

#### ref-api-reference sync with `web/api/urls.py`

[ref-api-reference](ref-api-reference): added `queryScopes/`, `listScheduledScans/`, `listSecret/`, `listExploit/`, advanced search (`advancedSearch/fields|validate|values`), Secator **worker pull** POST routes, clarified DataTables scope columns, `queryIp/` params (`ip_address`, optional `scan_id`/`target_id`), removed obsolete `/api/tools/whois` (etc.) entries; tools section lists only routes present in the API router.

#### Subdomains, endpoints, vulnerabilities (scan results)

New pages aligned with [usage-ip-addresses](usage-ip-addresses): [usage-subdomains](usage-subdomains), [usage-endpoints](usage-endpoints), [usage-vulnerabilities](usage-vulnerabilities). Sidebar (grouped with IP), [Usage](Usage), and [usage-scan-target](usage-scan-target) updated with a **Major scan result tabs** table and deep links.

#### IP addresses (scan results)

New user page [usage-ip-addresses](usage-ip-addresses) documenting the **IP Addresses** tab on scan detail (DataTable columns, important / unlink actions, endpoint jump, dashboard counts, Secator behaviour for IP literals), API usage (`queryIps/` vs `listIps/`, `toggle/ip/important/`, `action/scan/unlink_ips/`). Sidebar and [Usage](Usage) updated; cross-links from [usage-targets](usage-targets), [usage-scan-target](usage-scan-target). Developer section [IP addresses and scan membership (3.0)](dev-concepts-3.0#ip-addresses-and-scan-membership-30) and summary table row in [dev-concepts-3.0](dev-concepts-3.0). [ref-api-reference](ref-api-reference) clarified for `queryIps/` / `listIps/` and new action routes.

#### Documentation sync with `feature/secator-integration` (week of 2026-03-09)

Documentation updated to match recent commits on `feature/secator-integration`:

- **Installation**: Scheduled scans are run by a **loop inside the web container** (no separate cron daemon); wording corrected from "CRON job" to reflect the current implementation.
- **Make and commands** ([ref-make](ref-make)): New **Secator** section documenting `secator-init`, `secator-key`, `secator-load`, `secator-check`, `secator-health`. New **Update check** section for `make update-check`.
- **Scan parameters** ([usage-scan-params](usage-scan-params)): Explicit list of hardware-tier speed profiles (desktop, desktop_advanced, nuc, powerful, raspberry, vps) and when to use them.
- **Scopes** ([usage-scope](usage-scope)): New **Initiating scan on scope** section — start a scan for all targets in a scope from **Targets** → **Scopes** → **Start scan**.
- **Secator Tag routing** ([ref-secator-tag-routing](ref-secator-tag-routing)): New **Out-of-scope and synthetic IDs** subsection explaining that out-of-scope findings receive a synthetic ID and are not persisted.

**Validation:** Re-read updated pages against the listed commits; confirm Installation (scheduling), ref-make (Secator and update-check targets), and scope/scan-params wording match the current code. For future syncs, use this changelog entry as a checklist (installation, Make, scan params, scope, Secator tag routing).

#### Deprecated / Legacy (Secator) – clarification pass

Documentation updated to state clearly that the **Legacy scan system** is no longer used and is kept for **consultation only**: old scan and subscan results remain visible in the UI, but **no new Legacy scans or subscans can be started**; new scans use Secator only. Changes: [usage-scan-engine](usage-scan-engine), [usage-subscan](usage-subscan) (explicit "consultation only"); [usage-external-tool](usage-external-tool) (historical note on removed "Scan Engine / uses_tools"); [usage-wordlist](usage-wordlist) (Engine → Wordlists and legacy engine wording); [usage-roles_perms](usage-roles_perms) ("Secator configuration" instead of "scan engines"); [Support](Support) (3.0 intro, Celery archived note, volume-permission note for 3.0 container names); [ref-datatables-api-filters](ref-datatables-api-filters) (filter_scan_engine: Secator vs Legacy; listScanEngines legacy-only); [usage-tool-conf](usage-tool-conf) (Scan Engine as legacy); [Usage](Usage) (SubScan → Secator, Legacy Subscan as consultation only; Legacy Scan Engine label).

#### Workers – display, deploy validation, subscan worker choice, SSH key, stop scan

- **Worker column**: The worker that ran a scan (or "Local") is shown in **Scan History**, **Subscan History**, on the **Scan detail** page, and in the **Recent scan history** table on the scan engine detail page.
- **Subscan on a worker**: When starting a subscan (from Scan detail, Subdomains, or Target summary), **Advanced config** in the subscan modal includes **Run on worker** so you can run that subscan on a chosen worker. The worker used is displayed in the subscan history.
- **Deploy requirements**: UI deployment now **aborts** with a clear error if `SECATOR_ADDONS_API_KEY` is missing or still set to the default placeholder. See [install-worker](install-worker).
- **Deploy path validation**: The deploy path must be an absolute path with at least two segments (e.g. `/opt/worker`) and must not contain shell metacharacters (`;`, `$`, backticks, etc.). Paths like `/` or `/var` are rejected.
- **Deploy and restart errors**: When deploy or restart fails (e.g. docker compose error), the modal shows normalized error details so operators can see why the step failed without relying only on server logs.
- **Tunnel mode**: When using API access via SSH reverse tunnel, the tunnel binds to `0.0.0.0` on the worker host. The documentation now recommends restrictive firewall rules on that port. See [install-worker](install-worker#security-notes).
- **Default SSH key**: The web container generates an Ed25519 key at startup in `/home/rengine/.ssh` (volume `rengine_ssh_keys`). When adding a worker with Private key auth, leaving the key path empty uses this default. The worker form shows the public key and offers **Check connection** and **Install key** (for password-auth workers). See [install-worker](install-worker) and [usage-worker](usage-worker).
- **Stop scan / Stop subscan on remote workers**: Stopping a scan or subscan now works for scans running on a remote Secator worker. reNgine-ng connects via SSH and runs the standalone script in revoke mode in the container, using the same Secator revoke as for local runs (no process kill). See [usage-worker](usage-worker#stopping-a-scan-on-a-worker).

#### Documentation 3.x – Secator and scan parameters

Documentation updated for Secator: [Usage Secator](usage-secator), [Usage Secator Subscan](usage-secator-subscan). Legacy Scan Engine is archived (lightweight page for 2.x users and historical scans). External tools (Arsenal) section marked as removed in v3.0.0. **Scan parameters**: new page [Usage Scan parameters](usage-scan-params) documents the scan config hierarchy (organization → scope → target → launch override), where to configure options (threads, rate limit, proxy, profiles, etc.), and the shared schema; [Usage Secator](usage-secator), [Usage targets](usage-targets), [Usage organization](usage-organization), and [Usage scan target](usage-scan-target) updated with links to it.

#### Worker / scan parameters, OAuth, sidebar and screenshots

- Clarified worker selection process and scope restrictions in [usage-scan-params](usage-scan-params), [usage-scope](usage-scope), and [usage-worker](usage-worker).
- Updated [usage-oauth](usage-oauth) and [usage-scan-params](usage-scan-params) for clarity and functionality.
- Sidebar and documentation updated for scan parameters and worker management; new screenshots for org, scope, target, workers, and scan params.

---

### 📝 2026-02 – Backup-Restore, PgBouncer, Workers

- [Backup-Restore](Backup-Restore): detailed PostgreSQL backup and restore instructions, including optional data volume management.
- New [install-pgbouncer](install-pgbouncer); [install-worker](install-worker) and [usage-worker](usage-worker) for remote workers, deployment, and stopping scan/subscan.
- [Support](Support): scheduling commands and troubleshooting section.
- [usage-oauth](usage-oauth): simplified OAuth setup instructions.

### 📝 2026-02 – Secator and 3.x documentation overhaul

- [usage-secator](usage-secator), [usage-secator-subscan](usage-secator-subscan); legacy Scan Engine archived; usage-scan_target → usage-scan-target, usage-tool_conf → usage-tool-conf; new [usage-scan-engine](usage-scan-engine) (legacy); Secator screenshots.

### 📝 2026-02 – OAuth

- New page [usage-oauth](usage-oauth) and link from [Usage](Usage).

### 📝 2025-09 – Targets and fixes

- [usage-targets](usage-targets): new IP address workflow and screenshots.
- Install links (quick install, backward compatibility 2.2.0); [Backup-Restore](Backup-Restore): container name and command fixes.

### 📝 2025-08 – LLM, tutorial, install

- [usage-llm-gpu](usage-llm-gpu), [tutorial-reconnaissance](tutorial-reconnaissance); Changelog link to main repo CHANGELOG.md; Mermaid font colors on [Home](Home); [install-backward-compatibility](install-backward-compatibility), 2.2.0 reference.

### 📝 2025-03 – Arm64

- [Support](Support): arm64 install support for v2.1.0.

### 📝 2025-02 – Index, links, formatting

- Wiki index and pages updated; broken links fixed; Markdownlint fixes; breaking changes and `[!IMPORTANT]` callouts in [Installation](Installation); icon indentation fixed.

### 📝 2024-12 – Contributing

- [Contributing](Contributing) page re-added.

### 📝 2024-11 – Support, dependencies, menu, Ollama

- [Support](Support), [Dependencies](Dependencies); TOC on Support; Ollama troubleshooting and [usage-projects](usage-projects) update; menu reorganized and [Usage](Usage) links updated.

### 📝 2024-11 – 2.1.0 documentation branch

- Changelog added; upgrade procedure from 2.0.x to 2.1.0; installation link fixes; Win/Mac prerequisites; missing icons; sentence corrections.

### 📝 2024-08 / 2024-09 – Flat structure, install, tools

- Files moved and renamed for local display (flat structure: install-detailed.md, usage-*.md); [install-quick](install-quick) with screenshots; [Installation](Installation) update/uninstall section and screenshots; root and DB config warning on install; [install-detailed](install-detailed), [install-vps](install-vps) updates; tool name fix; Markdownlint and wording improvements.

### 📝 2024-07 – follow_redirect and cleanup

- [usage-scan-engine](usage-scan-engine): `follow_redirect` parameter for fetch_url scan engine.
- Removed Contributing.md and License.md; removed empty pages (Dependencies, FAQ); Security and Sidebar updated; README content moved to wiki; broken link fixed.

### 📝 2024-06 / 2024-07 – Naming and consistency

- Non-expiring Discord invitation link; typo fixes; "reNgine NG" → "reNgine-ng" across the wiki.

### 📝 2024-05 – Wiki creation and first reorganization

- Initial [Home](Home) page.
- Documentation added (install/, usage/, api/, backup/, community/, security/, static/, overrides/).
- Sidebar and page reorganization (Backup-Restore, Changelog, Community, etc.; Introduction → Home; Installation, Screenshots, Presentations, _Sidebar).
- Home, banner and title; image links updated; "reNgine" replaced by "reNgine NG"; typos; install/usage links; broken links and images; installation directory correction.

---

See [CHANGELOG.md](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CHANGELOG.md) for product changes.
