# 🔍 DataTables API filter query parameters

**Technical reference** for developers and integrators: optional query parameters accepted by server-side DataTables list endpoints. The frontend sends them via `ajax.data` using `buildDatatableFilterPayload(selectIdsToParamNames)`, where `selectIdsToParamNames` comes from the view context (e.g. `FILTER_CONTEXT_*` in `api.helpers.datatables`).

**Source of truth:** `FILTER_PARAM_*` and `FILTER_CONTEXT_*` in `web/api/helpers/datatables/filters.py`; table wiring in `web/api/helpers/datatables/table_config.py`.

---

## 📋 Endpoint → parameters

| Endpoint (API / ViewSet) | Query parameter | Type | Semantics | UI select id |
|--------------------------|-----------------|------|-----------|--------------|
| listScanHistory | filter_organization | list | Restricts to these organization names. | filterByOrganization |
| listScanHistory | filter_scope | list | Restricts to scans whose target belongs to one of these **scope** names (target–scope M2M). | filterByScope |
| listScanHistory | filter_status | list | Scan status labels (e.g. Running, Completed). Resolved via get_scan_status_codes_for_labels. | filterByScanStatus |
| listScanHistory | filter_target | list | Restricts to these target values. | filterByTarget |
| listScanHistory | filter_scan_engine | list | Restricts to these scan/engine labels. **Secator:** workflow or scan name. **Legacy:** engine label (consultation only). | filterByScanType |
| listDatatableSubscans | filter_organization | list | Same as listScanHistory. | filterByOrganization |
| listDatatableSubscans | filter_scope | list | Same semantics as listScanHistory `filter_scope`. | filterByScope |
| listDatatableSubscans | filter_status | list | Task status labels (e.g. In Progress, Successful). Resolved via get_task_status_codes_for_labels. | filterByScanStatus |
| listDatatableSubscans | filter_target | list | Same as listScanHistory. | filterByTarget |
| listDatatableSubscans | filter_scan_engine | list | Same as listScanHistory (Secator workflow/scan name or Legacy engine name). | filterByScanType |
| listTargets | filter_organization | list | Restricts to targets in these organizations. | filterByOrganization |
| listTargets | filter_scope | list | Restricts to targets in these scope names. | filterByScope |
| listScopes (scopes-datatable-list) | filter_organization | list | Restricts to scopes in these organization names. | filterByOrganization |
| listScopes | filter_scope_type | list | Scope type labels. Resolved via get_scope_type_values_for_labels. | filterByScopeType |
| listOrganizations | filter_name | list | Restricts to organizations whose name is in the list. | filterByName |
| listWordlists | filter_name | list | Restricts to wordlists whose name is in the list. | filterByName |
| listScanEngines | filter_engine_name | list | Restricts to engines whose engine_name is in the list. **Legacy only** (consultation); new scans use Secator. | filterByEngineName |
| listS3Buckets | filter_bucket_name | list | Restricts to buckets whose name is in the list. | filterByBucketName |

---

## Parameter format

- Parameters are sent as **lists** (multiple values). The frontend may send either `param[]=v1&param[]=v2` or repeated `param=v1&param=v2`. The backend uses `get_request_filter_list(request, param_key)` which accepts both.
- All parameters are **optional**. Omitted or empty means no filter on that dimension.

---

## Other filter params (defined but not in table above)

Used by other endpoints or reserved for future use:

- filter_http_status, filter_page_title, filter_subdomain: subdomain/endpoint tables.
- filter_severity, filter_source: vulnerability tables.

See `FILTER_PARAM_*` and `FILTER_CONTEXT_*` in `web/api/helpers/datatables/filters.py` for the full list and mapping from UI select IDs to query parameter names.

---

## ScanHistoryFilterChoices (filter dropdown data)

`GET /api/scanHistoryFilterChoices/?project=<slug>` returns a single payload for populating the scan-history / subscan-history filter selects:

| Key | Type | Use |
|-----|------|-----|
| `organizations` | list of strings | filterByOrganization (org names) |
| `scopes` | list of strings | filterByScope (scope names for targets that have scan history in the project) |
| `scan_status_labels` | list of strings | filterByScanStatus on scan-history page |
| `task_status_labels` | list of strings | filterByScanStatus on subscan-history page |
| `targets` | list of strings | filterByTarget |
| `scan_engines` | list of strings | filterByScanType (Secator: workflow/scan names; Legacy: engine names, for consultation only) |

The frontend calls `populateScanHistoryFilterChoices(projectSlug, url, context)` with `context` either `'scan_history'` (uses `scan_status_labels`) or `'subscan_history'` (uses `task_status_labels`).

---

## DataTables filter warnings (DEBUG only)

When `apply_filter_list_in` / `apply_filter_list_in_by_param` receive malformed or unexpected values, they log a warning and leave the queryset unchanged. To inspect these warnings without scanning server logs:

- **Endpoint:** `GET /api/health/datatables-filters/`
- **Availability:** Only when `settings.DEBUG` is `True`; otherwise 404.
- **Response:** JSON with `warnings` (list of strings) collected since process start.
- **Clear:** `GET /api/health/datatables-filters/?clear=1` returns current warnings and clears the in-memory list for the current process.

Use this in development to spot bad query parameters or drift between frontend filter values and backend expectations. Optionally link from the app footer or a debug page when `DEBUG` is True (see `web/static/custom/datatables/README.md`).
