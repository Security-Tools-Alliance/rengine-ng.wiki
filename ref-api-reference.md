# 📚 API reference (full, by category)

Exhaustive reference of the reNgine-ng REST API for integrators and tools that rely on reNgine-ng for reconnaissance. Base URL: `<deployment_base_url>/api/`. Authentication: [API (developer reference)](ref-api) and [Using the API](usage-api). For DataTables list endpoints, pagination and filter parameter names are in [DataTables API filters](ref-datatables-api-filters).

**Source of truth:** route registration in the repository file `web/api/urls.py` (plus `router.register` ViewSets). If a path is not listed below, it is not exposed under `/api/` in that revision. Legacy standalone `tools/whois`, `cms_detector`, etc. are **not** mounted in the current API router (WHOIS-style data is ingested via Secator / findings instead).

---

## 1. 🔐 Authentication and base

- **Header:** `Authorization: Api-Key <your_api_key>`. No CSRF when using API key.
- **Base URL:** `https://<host>/api/`
- Key management and usage: [Using the API](usage-api). Technical summary: [API (developer reference)](ref-api).

---

## 2. Projects and structure

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| POST | `action/create/project` | query: `name` | — | `{ status, project_name }` |
| GET | `listOrganizations/` | — | query: `project` (slug) | `{ "organizations": [...] }` |
| GET | `listTargets/` | — | query: `slug` (project). DataTables: start, length, search, order, filter_* | DataTables format. See [ref-datatables-api-filters](ref-datatables-api-filters). |
| GET | `listDatatableOrganizations/` | — | query: `slug`. DataTables params | DataTables format |
| GET | `listScopes/` | — | query: `slug` (project). DataTables params | DataTables format (scopes list UI) |
| GET | `queryScopes/` | — | query: optional `project` (slug) | `{ "scopes": [ { "name": "..." }, ... ] }` — scope names for dropdowns / filters |
| GET | `queryTargetsWithoutOrganization/` | — | query: `project` (slug) | Targets not in any organization |
| GET | `queryTargetsInOrganization/` | — | query: `organization_id` | Targets in that organization |

---

## 3. Targets

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| POST | `add/target/` | body: `domain_name`, `slug` (project slug) | body: `h1_team_handle`, `description`, `organization` | `{ status, message, domain_name, target_id, initiate_scan_url }` |

---

## 4. Scans (history, launch, control)

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `listScanHistory/` | — | query: `project` (slug). Pagination: `start`+`length` or `page`+`page_size`. Filters: filter_organization, filter_status, filter_target, filter_scan_engine | With pagination: DataTables format. Without: JSON array of scan history |
| GET | `scanHistoryFilterChoices/` | — | query: `project` (slug) | `{ organizations, scopes, scan_status_labels, task_status_labels, targets, scan_engines }` |
| GET | `listDatatableSubscans/` | — | query: `project`. DataTables params | DataTables format. See [ref-datatables-api-filters](ref-datatables-api-filters). |
| GET | `listScheduledScans/` | — | query: `slug` (project). DataTables params | DataTables format (scheduled scans) |
| POST | `listSubScans/` | body: one of `scan_history_id`, `target_id`, `domain_id`, `subdomain_id` | body: `limit` | `{ status, total_count, limit, results }` |
| POST | `action/start/scan/` | body: target, scan/workflow selection (see view) | — | Scan started |
| POST | `action/stop/scan/` | — | query/body: scan identifier | Scan stopped |
| POST | `action/stop/activity/` | — | query: `scan_id`, `target_id` | Activity stopped |
| GET | `scan_status/` | — | — | Ongoing and upcoming scans |
| GET | `fetch/results/subscan/` | — | query: `subscan_id` | SubScan result (type-dependent: ports, vulns, endpoints, dirs, subdomains, etc.) |

---

## 5. Recon results (list and query endpoints)

All list endpoints below support DataTables pagination, ordering, and search when used with the corresponding params; filter param names: [ref-datatables-api-filters](ref-datatables-api-filters).

**DataTables list endpoints (GET, project or scan context via query params):**

| Method | Path | Scope / query params | Response |
|--------|------|----------------------|----------|
| GET | `listDatatableSubdomain/` | `slug` (project), `scan_id`, `target_id` as required by page | DataTables (rich subdomain columns) |
| GET | `listSubdomains/` | `scan_id` for scan-bound rows | DataTables |
| GET | `listEndpoints/` | `scan_id` (and related context as used by the template) | DataTables |
| GET | `listDirectories/` | scan context | DataTables |
| GET | `listVulnerability/` | scan context; optional `filter_severity`, `filter_source` | DataTables |
| GET | `listSecret/` | scan context | DataTables |
| GET | `listExploit/` | scan context | DataTables |
| GET | `listInterestingSubdomains/` | scan context | DataTables |
| GET | `listInterestingEndpoints/` | scan context | DataTables |
| GET | `listSubdomainChanges/` | `scan_id` / `target_id` / `project` per view | DataTables |
| GET | `listEndPointChanges/` | same pattern as subdomain changes | DataTables |
| GET | `listIps/` | optional `scan_id` | `IpAddressViewSet`: with `scan_id`, subdomains that have IPs; without, flat `IpAddress` list (alternate UI, not the scan-detail IP tab) |
| GET | `queryIps/` | `scan_id` and/or `target_id`, optional `port` | With DataTables `start`/`length`: server-side JSON; without: `{"ips": [...]}`. **Scan detail IP tab** uses this endpoint. |
| GET | `listActivityLogs/` | scan/project context | DataTables |
| GET | `listScanLogs/` | scan context | DataTables |

**Query endpoints (GET unless noted):**

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `queryTechnologies/` | — | scan_id or target/domain context | Technologies |
| GET | `queryPorts/` | — | scan/target context | Ports |
| GET | `queryIp/` | query: `ip_address` | `scan_id` or `target_id` (scopes lookup to that scan/target) | Single IP object (`IpSerializer`); 404 if not found |
| GET | `queryInterestingSubdomains/` | — | — | Interesting subdomains |
| GET | `querySubdomains/` | — | scan/target context | Subdomains |
| GET | `queryEndpoints/` | — | scan/target context | Endpoints |
| GET | `certificates/` | — | scan/target context | Certificates |
| GET | `queryOsintUsers/` | — | — | OSINT users |
| GET | `queryMetadata/` | — | `scan_id` | Metadata |
| GET | `queryEmails/` | — | — | Emails |
| GET | `queryEmployees/` | — | — | Employees |
| GET | `queryDorks/` | — | — | Dorks |
| GET | `queryDorkTypes/` | — | — | Dork types |

### Advanced DataTable search (subdomains, endpoints, vulnerabilities, IPs)

Used by the **Build filter** / advanced search box on supported tables. Authenticated session or API key as for other `/api/` routes.

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `advancedSearch/fields/` | query: `context` = `subdomains` \| `endpoints` \| `vulnerabilities` \| `ips` | — | Field catalog, operators, joiners, syntax note |
| POST | `advancedSearch/validate/` | body JSON: `expression`, `context` (same values) | — | Validation result (`valid`, errors/warnings) |
| GET | `advancedSearch/values/` | query: `context`, `field` | `project`, `scan_history`, `q` (prefix), `limit` | Distinct values for UI autocomplete |

---

## 6. Notes and keywords

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| POST | `add/recon_note/` | body: `title`, `project` (slug) | body: `description`, `scan_history_id`, and **either** `subdomain_id` **or** `ip_address_id` (never both) | `{ status, error, id }` |
| GET | `listTodoNotes/` | — | project/scan context | Todo notes |
| GET | `listInterestingKeywords/` | — | project/scan context | Interesting keywords |

---

## 7. Files and export

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `scan-files/<path:relative_path>` | path: relative_path (project-scoped) | — | File content or stream |
| GET | `getFileContents/` | — | query: file type/path (e.g. gf_pattern, nuclei_template) | File contents (custom scan assets). Unsupported params may return 410. |
| GET | `vulnerability/report/` | — | scan/target/project context | Vulnerability report |
| GET | `fetchScreenshots/` | — | — | Screenshots |
| GET | `queryAllScanResultVisualise/` | — | — | Data for visualisation |
| POST | `fetch/most_vulnerable/` | — | body: `slug`, optional `scan_history_id`, `target_id` | Most vulnerable targets |
| POST | `fetch/most_common_vulnerability/` | — | body: `slug`, optional `scan_history_id`, `target_id`, `limit`, `ignore_info` | Most common vulns |

---

## 8. Actions (delete, toggle)

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| POST | `action/subdomain/delete/` | — | body/query: subdomain id | Subdomain deleted |
| POST | `action/vulnerability/delete/` | — | query: `id` (vulnerability_id) | Vulnerability deleted |
| POST | `action/rows/delete/` | — | body: row ids / model info | Rows deleted |
| POST | `toggle/subdomain/important/` | body: `subdomain_id` | — | Toggle important status |
| POST | `toggle/ip/important/` | body: `ip_address_id` | — | Toggle important status on `IpAddress` |
| POST | `action/scan/unlink_ips/` | body: `scan_history_id`, `ip_address_ids` | — | Remove IP–subdomain M2M links for subdomains in that scan only; ignores IDs not in scan (`warnings` possible) |
| POST | `action/target/unlink_ips/` | body: `target_id`, `ip_address_ids` | — | Unlink selected IPs from the target across its scans (broader than scan-only unlink); ignores IDs not linked to target (`warnings` possible) |
| POST | `action/initiate/subtask/` | — | body: task/scan and target context | Subtask initiated |

---

## 9. Tools (CSRF, domain history, GF, LLM, Ollama)

Routes below are the ones registered under `/api/` in `web/api/urls.py`.

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `tools/csrf_token/` | — | — | CSRF token (for session auth) |
| GET | `tools/domain_ip_history` | — | query params per view | Domain IP history |
| GET | `tools/gf_list/` | — | — | GF patterns list |
| GET/POST | `tools/llm_vulnerability_report/` | — | — | LLM vulnerability report |
| GET/POST | `tools/llm_get_possible_attacks/` | — | — | LLM attack suggestions |
| GET | `tools/llm_models/` | — | — | LLM models |
| GET | `tools/available_ollama_models/` | — | — | Available Ollama models |
| GET | `tool/ollama/` | — | — | Ollama manager |
| GET | `tool/ollama/<path:model_name>/` | path: model_name | — | Ollama model detail |
| GET | `tools/cidr_discovery/` | query: `ip_address` (unless `probe=current_dns`) | `probe=current_dns` (returns system resolvers only), `scan_id`, `dns_servers`, `use_system_fallback` | Discovery payload (`ip_address` list, hostnames, domains, `ping_required`, `range_warning`, DNS metadata, etc.); `400` on validation errors |
| POST | `tools/cidr_discovery/` | body: `ip_address` | `scan_id`, `dns_servers`, `use_system_fallback` | Same as GET |
| POST | `tools/ping_hosts_v2/` | body: `ip_list` (JSON array of IP strings) | `scan_id` (optional; ties progress to IP scan UI) | `{ status, task_id }`; run is asynchronous |
| GET | `tools/ping_hosts_v2/` | query: `task_id` | — | `{ status, task_status, result, message }` — poll until `task_status` is `completed` or `failed`; `404` if unknown/expired |

Used by **Add Target** → IP/CIDR DNS discovery and alive checks (Secator **fping**). API key or session auth as for other `/api/` routes.

---

## 10. Secator (workflows, tasks, scans, workers)

**Workflows**

| Method | Path | Required params | Response |
|--------|------|-----------------|----------|
| POST | `workflows/create/` | body: workflow definition | Created workflow |
| GET | `workflows/<workflow_id>/` | path: workflow_id | Workflow detail |
| PUT | `workflows/<workflow_id>/update/` | path: workflow_id, body | Updated |
| DELETE | `workflows/<workflow_id>/delete/` | path: workflow_id | Deleted |
| GET | `workflows/<workflow_id>/tasks/` | path: workflow_id | Workflow tasks |
| GET | `workflows/available/` | — | Available workflows |
| POST | `workflows/load-builtin/` | — | Load built-in workflows |

**Tasks**

| Method | Path | Required params | Response |
|--------|------|-----------------|----------|
| POST | `tasks/create/` | body: task definition | Created task |
| GET | `tasks/<task_id>/` | path: task_id | Task detail |
| PUT | `tasks/<task_id>/update/` | path: task_id, body | Updated |
| DELETE | `tasks/<task_id>/delete/` | path: task_id | Deleted |
| GET | `tasks/available/` | — | Available tasks |
| POST | `tasks/load-builtin/` | — | Load built-in tasks |

**Scans**

| Method | Path | Required params | Response |
|--------|------|-----------------|----------|
| POST | `scans/create/` | body: scan definition | Created scan |
| GET | `scans/<scan_id>/` | path: scan_id | Scan detail |
| PUT | `scans/<scan_id>/update/` | path: scan_id, body | Updated |
| DELETE | `scans/<scan_id>/delete/` | path: scan_id | Deleted |
| POST | `scans/load-builtin/` | — | Load built-in scans |

**Profiles**

| Method | Path | Response |
|--------|------|----------|
| POST | `profiles/load-builtin/` | Load built-in profiles |
| GET | `profiles/default-opts/` | Default profile options |

**Secator hooks (runner/finding CRUD)**

| Method | Path | Response |
|--------|------|----------|
| POST | `secator/runners` | Runner created |
| PUT | `secator/runner/<runner_id>` | Runner updated |
| POST | `secator/findings` | Finding created |
| PUT | `secator/finding/<finding_id>` | Finding updated |

**Other Secator**

| Method | Path | Required params | Response |
|--------|------|-----------------|----------|
| GET | `secator/input-types-targets` | — | Input types and targets for Secator |
| GET | `secator/selection/` | — | Secator selection (workflows, scans, tasks) |
| GET | `secator/scan-params-effective-html/` | — | Effective scan params (HTML) |
| POST | `secator/scan-params-effective-preview/` | body: scan config | Effective params preview |
| GET | `secator/health/` | — | Secator health |
| GET | `secator/workers/` | — | Workers list (ViewSet: list/create/detail/update/delete per DRF router) |
| POST | `secator/worker/<int:worker_id>/check/` | path: `worker_id` | Worker check-in (push/health from worker agent) |

**Worker pull mode (HTTPS agent, no SSH execution)**

Authenticated with **`X-Rengine-Worker-Pull-Token`** (not the user API key). CSRF-exempt POST handlers.

| Method | Path | Body / behaviour | Response |
|--------|------|------------------|----------|
| POST | `secator/workers/<int:worker_id>/pull/claim/` | — | `204` if no work; else `{ command_id, kind, payload }` |
| POST | `secator/workers/<int:worker_id>/pull/complete/` | JSON: `command_id` (UUID string), `ok` (bool), optional `error` | `{ ok: true }` or error status |
| POST | `secator/workers/<int:worker_id>/pull/checkin/` | JSON optional: `api_reachable`, `last_error` | `{ ok: true }` |

---

## 11. Configuration (engines, wordlists, S3)

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `listEngines/` | — | — | Scan engines list |
| GET | `listScanEngines/` | — | query: `slug`. DataTables params | DataTables format |
| GET | `listWordlists/` | — | query: `slug`. DataTables params | DataTables format |
| GET | `listS3Buckets/` | — | query: `scan_history`. DataTables params | DataTables format (S3 buckets for a scan) |

---

## 12. Search and meta

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `search/` | — | query: `query` | Universal search results |
| GET | `search/history/` | — | — | Search history |
| GET | `rengine/update/` | — | — | Update check |
| GET | `health/datatables-filters/` | — | DEBUG only. Optional `clear=1` | Filter warnings (DEBUG) or 404 |
| GET | `uncommon-web-ports/` | — | — | Uncommon web ports |

---

## 13. Subdomain names and misc

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `subdomain/names/` | — | project/scan context | Subdomain names list |

---

## Route definitions

Full route and ViewSet definitions: `web/api/urls.py` in the repository. Response shapes: `web/api/serializers.py`.
