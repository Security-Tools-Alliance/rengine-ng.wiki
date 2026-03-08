# 📚 API reference (full, by category)

Exhaustive reference of the reNgine-ng REST API for integrators and tools that rely on reNgine-ng for reconnaissance. Base URL: `<deployment_base_url>/api/`. Authentication: [API (developer reference)](ref-api) and [Using the API](usage-api). For DataTables list endpoints, pagination and filter parameter names are in [DataTables API filters](ref-datatables-api-filters).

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
| GET | `listOrganizations/` | — | query: `project` (slug) | List of organizations |
| GET | `listScopes/` | — | query: `project` (slug) | List of scopes |
| GET | `listTargets/` | — | query: `slug` (project). DataTables: start, length, search, order, filter_* | DataTables format. See [ref-datatables-api-filters](ref-datatables-api-filters). |
| GET | `listDatatableOrganizations/` | — | query: `slug`. DataTables params | DataTables format |
| GET | `listScopes/` (ViewSet list) | — | query: `slug`. DataTables params | DataTables format (scopes) |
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
| GET | `scanHistoryFilterChoices/` | — | query: `project` (slug) | `{ organizations, scan_status_labels, task_status_labels, targets, scan_engines }` |
| GET | `listDatatableSubscans/` | — | query: `project`. DataTables params | DataTables format. See [ref-datatables-api-filters](ref-datatables-api-filters). |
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

| Method | Path | Scope param | Response |
|--------|------|-------------|----------|
| GET | `listDatatableSubdomain/` | project/scan/target (view-dependent) | DataTables |
| GET | `listSubdomains/` | — | DataTables |
| GET | `listEndpoints/` | — | DataTables |
| GET | `listDirectories/` | — | DataTables |
| GET | `listVulnerability/` | — | DataTables |
| GET | `listInterestingSubdomains/` | — | DataTables |
| GET | `listInterestingEndpoints/` | — | DataTables |
| GET | `listSubdomainChanges/` | — | DataTables |
| GET | `listEndPointChanges/` | — | DataTables |
| GET | `listIps/` | — | DataTables |
| GET | `listActivityLogs/` | — | DataTables |
| GET | `listScanLogs/` | — | DataTables |

**Query endpoints (GET unless noted):**

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `queryTechnologies/` | — | scan_id or target/domain context | Technologies |
| GET | `queryPorts/` | — | scan/target context | Ports |
| GET | `queryIps/` | — | scan/target context | IPs |
| GET | `queryIp/` | — | query: ip identifier | IP details |
| GET | `queryInterestingSubdomains/` | — | — | Interesting subdomains |
| GET | `querySubdomains/` | — | scan/target context | Subdomains |
| GET | `queryEndpoints/` | — | scan/target context | Endpoints |
| GET | `certificates/` | — | scan/target context | Certificates |
| GET | `queryOsintUsers/` | — | — | OSINT users |
| GET | `queryMetadata/` | — | — | Metadata |
| GET | `queryEmails/` | — | — | Emails |
| GET | `queryEmployees/` | — | — | Employees |
| GET | `queryDorks/` | — | — | Dorks |
| GET | `queryDorkTypes/` | — | — | Dork types |

---

## 6. Notes and keywords

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| POST | `add/recon_note/` | body: `title`, `project` (slug) | body: `description`, `scan_history_id`, `subdomain_id` | `{ status, error, id }` |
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
| POST | `action/initiate/subtask/` | — | body: task/scan and target context | Subtask initiated |

---

## 9. Tools (whois, CMS, CVE, WAF, LLM)

| Method | Path | Required params | Optional params | Response |
|--------|------|-----------------|-----------------|----------|
| GET | `tools/csrf_token/` | — | — | CSRF token (for session auth) |
| GET | `tools/whois/` | — | query: domain/url | WHOIS |
| GET | `tools/reverse/whois/` | — | query params | Reverse WHOIS |
| GET | `tools/domain_ip_history` | — | — | Domain IP history |
| GET | `tools/cms_detector/` | — | query: `url` | CMS detection |
| GET | `tools/cve_details/` | — | query: `cve_id` | CVE details |
| GET | `tools/waf_detector/` | — | — | WAF detection |
| GET | `tools/gf_list/` | — | — | GF patterns list |
| GET/POST | `tools/llm_vulnerability_report/` | — | — | LLM vulnerability report |
| GET/POST | `tools/llm_get_possible_attacks/` | — | — | LLM attack suggestions |
| GET | `tools/llm_models/` | — | — | LLM models |
| GET | `tools/available_ollama_models/` | — | — | Available Ollama models |
| GET | `tool/ollama/` | — | — | Ollama manager |
| GET | `tool/ollama/<path:model_name>/` | path: model_name | — | Ollama model detail |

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
| GET | `secator/workers/` | — | Workers list (ViewSet) |
| POST | `secator/worker/<worker_id>/check/` | path: worker_id | Worker check-in |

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
