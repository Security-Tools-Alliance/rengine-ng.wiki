# 🧩 Concepts and centralizations (3.0)

Version 3.0 introduced clear **concepts and centralizations**: a single place for scan parameters, DataTables, paths, logging, and HTML escaping. This page summarizes what to use and what not to duplicate.

---

## ⚙️ Scan config

- **Hierarchy**: User override (at scan launch) → Target → Scope → Organization → defaults. Only keys present at a lower level override the level above.
- **Single schema**: Organization, Scope, Target, and ScanHistory share the same `scan_config` JSONField (profiles, threads, rate_limit, timeout, retries, delay, proxy, user_agent, request_headers, follow_redirect, depth, extra_config).
- **Backend**: `web/targetApp/services/scope_params.py`
  - `resolve_scan_params(target, scope, organization, user_override)` — computes effective config for a run.
  - `build_effective_params_display(target, scope, organization)` — builds annotated display data for the UI.
  - `parse_scan_config_from_post(post, prefix, profiles_dict, existing_config)` — converts form data into the `scan_config` structure.
- **UI**: `web/templates/shared/_scan_params_block.html`, `web/static/custom/scan_params.js` (non-scan pages), `secator_scan_core.js` (scan launch).
- **Rule**: Do not duplicate resolution logic; do not add parameters outside this schema without extending it centrally.

---

## DataTables

- All DataTables use **server-side processing**; one shared set of backend and frontend helpers.
- **Backend**: `web/api/helpers/datatables/` (e.g. filters, column_maps, table_config, actions). Constants `FILTER_PARAM_*`, `FILTER_CONTEXT_*` are the source of truth for filter query params and UI select IDs.
- **Frontend**: `web/static/custom/datatables/` (escape, layout, cookies, columns, rowgroup, filters, config, actions, init, tooltips, column_definitions). Load order is defined in the frontend rule.
- **API reference**: [DataTables API filters](ref-datatables-api-filters) for list endpoints and query parameters.
- **Rule**: When adding or changing columns or filters, update the corresponding maps, contexts, and column definitions in one place; do not scatter DataTables logic.

See [DataTables (backend and frontend)](dev-datatables) for the full checklist.

---

## Logging

- Use **`ModuleLogger`** and **`logger.log_line(...)`** only. Do not call `logger.info`, `logger.debug`, etc. directly.
- For messages that can contain user, request, or database data, use **`%`-style formatting** with arguments (see [Security centralization](dev-security-central)); no f-strings for such data.
- **Rule**: No duplicate log formatting; no f-strings in log messages for externally controlled data (see `rengine-ng-security.mdc`).

---

## Secator

- Workflows, scans, and tasks are loaded via `get_configs_by_type("workflow" | "scan" | "task")` (inside the web container).
- **Integration**: Service layer in `web/reNgine/secator/`; do not duplicate Secator orchestration in views.
- **Finding provenance**: When persisting Secator payloads, repositories use shared helpers to **extract and merge tool/source strings** (e.g. `extract_secator_tool_source`, subdomain source merge) so findings stay traceable—do not fork ad-hoc source parsing per model.
- **Reference**: Rule `rengine-ng-secator.mdc` and skill `rengine-ng-context` for commands and documentation links.

---

## Scheduling

- Scheduled scans are driven by a **CRON** job in the web container (`run_scheduled_scans`). Celery Beat is no longer used.
- Do not reintroduce scheduling logic elsewhere; keep it in the existing command and cron setup.

---

## Project layout (overview)

- **`web/`** — Application code: Django apps (targetApp, startScan, api, scanEngine, dashboard, recon_note, etc.), `api/` for REST views and URL routing, `reNgine/` for core (Secator integration, utilities, path/validators, definitions).
- **`reNgine.core`** (or equivalent under `web/reNgine/`) — Centralized modules (path, validators); do not duplicate these.
- **Docker** — Repository root is the project root; inside the web container the app path is typically `/home/rengine/rengine` (mapped from `web/`).

---

## WebSocket / real-time

Real-time scan status updates use **WebSocket** (Django Channels). To modify or debug: routing is in `web/api/ws_urls.py`, consumers in `web/api/consumers.py` (e.g. scan progress); sending logic and channel groups are in `web/reNgine/utilities/websocket.py`.

---

## IP addresses and scan membership (3.0)

- **IP literals**: Normalize and validate with `reNgine.core.ip_literal` where a single canonical definition is needed.
- **No Subdomain row for numeric hosts**: `SubdomainRepository.get_or_create_from_host` does not create a subdomain for IP literals; IP-backed assets use `IpAddress` and `EndPoint.ip_address` (see `EndpointRepository`, `startScan.services.host_assignment`).
- **“IP linked to this scan”**: Use `reNgine.services.scan_finding_metrics` (`ip_address_ids_in_scan`, `partition_ip_address_ids_for_scan_history`, etc.). `scan_lookups.ip_exists_in_scan` delegates there—avoid parallel filter logic.
- **Mutually exclusive `subdomain_id` / `ip_address_id` in APIs**: Use `api.helpers.subdomain_ip_xor` and `api.helpers.secator_scan_target_request` (`coerce_json_ip_address_ids`, `positive_ip_ids`, etc.).

User-facing overview: [IP addresses (scan results)](usage-ip-addresses).

---

## Summary: single source to respect

| Concern | Module / location | Key helpers / usage |
|---------|-------------------|---------------------|
| **Paths (safe)** | `reNgine.core.path`, `reNgine.core.validators` | `resolve_results_dir_under_base`, `safe_rmtree`, `is_safe_path`, `sanitize_path_component` |
| **HTML escaping (client)** | `web/static/custom/custom.js`, `web/static/custom/datatables/escape.js` | `htmlEncode`, `safeText`, `safeAttr`, `safeBadge`, `safeLink`, `safeTooltipTitle` |
| **DataTables** | `web/api/helpers/datatables/`, `web/static/custom/datatables/` | Column maps, `FILTER_PARAM_*`, `FILTER_CONTEXT_*`, init helpers, column_definitions |
| **Scan parameters** | `web/targetApp/services/scope_params.py` | `resolve_scan_params`, `build_effective_params_display`, `parse_scan_config_from_post` |
| **Logging** | `ModuleLogger` + `log_line` | No direct `logger.info`/`logger.debug`; `%` formatting for user/request/DB data |
| **IP in scan / IP APIs** | `reNgine.services.scan_finding_metrics`, `api.helpers.subdomain_ip_xor`, `secator_scan_target_request`, `reNgine.core.ip_literal` | See section [IP addresses and scan membership (3.0)](#ip-addresses-and-scan-membership-30) above |

For security details (paths, logs, URLs, XSS, exceptions), see [Security centralization](dev-security-central).
