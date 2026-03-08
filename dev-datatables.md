# 📊 DataTables (backend and frontend)

All DataTables in reNgine-ng use **server-side processing** and a single set of backend and frontend helpers. This page describes where everything lives and what to update when adding or changing tables, columns, or filters.

---

## 🔧 Backend (`web/api/helpers/datatables/`)

| File | Role |
|------|------|
| **filters.py** | Filter application: `get_request_filter_list`, `apply_filter_list_in`, etc.; used by views to apply `FILTER_PARAM_*` query params to querysets. |
| **column_maps.py** | Column index → ordering field mapping; `DATATABLE_COLUMN_MAP_*` constants per table. |
| **table_config.py** | Shared table configuration and constants. |
| **actions.py** | Action-related helpers for datatable responses. |
| **health.py** | DEBUG-only endpoint for filter warnings (e.g. `/api/health/datatables-filters/`). |
| **__init__.py** | Exposes `FILTER_PARAM_*`, `FILTER_CONTEXT_*`, and other public helpers. |

- **`FILTER_PARAM_*`** and **`FILTER_CONTEXT_*`** in `web/api/helpers/datatables.py` (or the package) are the **source of truth** for filter query parameter names and for the mapping from UI select IDs to those params. When you add or rename a filter, update both the backend constants and the corresponding `<select id="...">` in the filter partials.
- **Datatable action URLs** must use **absolute base paths** (no relative paths) so that actions work correctly across contexts (e.g. different project or scan pages).

---

## Frontend (`web/static/custom/datatables/`)

Load order (as in base template) must be respected: **escape** first, then layout, cookies, columns, rowgroup, filters, config, actions, init, tooltips, column_definitions.

| Module | Role |
|--------|------|
| **escape.js** | Canonical escaping for renderers and dynamic HTML: `safeText`, `safeAttr`, `safeBadge`, `safeLink`, `safeTooltipTitle`. Use these for any content from server or user. |
| **layout.js** | Scroller options, length menu, page length, `getRengineDatatableLayoutFull`. |
| **cookies.js** | Cookie read/write for row-group and preferences. |
| **columns.js** | `getColumnIndexByName`, `rengineColumnByName`, `getRengineDatatableOrderFromNames`. |
| **rowgroup.js** | `getRengineRowGroupInitialState`, row-group selector attachment. |
| **filters.js** | `getRengineDatatableFilterParams`, `buildRengineDatatableAjaxData`, `attachDatatableFilters`, multi-select and reset. |
| **config.js** | Central element IDs: `RENGINE_DATATABLE_FILTER_PARAMS_SCRIPT_ID`, `RENGINE_DATATABLE_ROW_GROUP_CONFIG_SCRIPT_ID`; row-group config helpers. |
| **actions.js** | Action column renderers (e.g. subdomain, vulnerability, target), `confirmDeleteRow`, `renderScanSummaryBadges`. Uses `safeAttr`/`safeText` from escape.js. |
| **init.js** | `getRengineDatatableConfig`, `initServerSideDataTable`, **`initRengineServerSideDataTable`** (main entry point). |
| **tooltips.js** | `getRengineDatatableDrawCallbackTooltips` for drawCallback tooltip refresh. |
| **column_definitions.js** | Shared column arrays and default order/rowGroup (e.g. `RENGINE_VULN_DATATABLE_COLUMNS`, `RENGINE_SUBDOMAIN_DATATABLE_COLUMNS`). Single source of truth; keep in sync with backend column maps. |

- Use **`window.RENGINE_DATATABLE_FILTER_PARAMS_SCRIPT_ID`** and **`window.RENGINE_DATATABLE_ROW_GROUP_CONFIG_SCRIPT_ID`** (from config.js) instead of hardcoding script element IDs.
- Filter select IDs (e.g. `filterByOrganization`, `filterByScanStatus`, `filterByTarget`) must match the backend **`FILTER_CONTEXT_*`** mapping and the `id` of the corresponding `<select>` in the filter partials under `web/templates/base/_items/datatables_filters/`.

---

## Filter partials

Filter UI lives in `web/templates/base/_items/datatables_filters/` (e.g. `filters_scan_history.html`, `filters_scope_list.html`, `filters_target_list.html`). The `id` of each filter `<select>` must match the key used in `FILTER_CONTEXT_*` for that view so that `buildRengineDatatableAjaxData` / `getRengineDatatableFilterParams` send the correct query params.

---

## Checklist

### Adding or changing a column

1. Update the corresponding **column map** in the backend (`DATATABLE_COLUMN_MAP_*` in `web/api/helpers/datatables/` or column_maps).
2. Update the **serializer** and **viewset** ordering if the column is orderable.
3. Update the **frontend** `columns` array and any `columnDefs` in JS/template so that the `name` property matches the backend and indices stay in sync.
4. Ensure every column definition has a **`name`** (e.g. `{ data: "id", name: "id" }`); `getColumnIndexByName` and `rengineColumnByName` depend on it.

### Adding or changing a filter

1. Define or update **`FILTER_PARAM_*`** and **`FILTER_CONTEXT_*`** in the backend (e.g. in `web/api/helpers/datatables.py` or the datatables package).
2. Add or update the filter **partial** in `web/templates/base/_items/datatables_filters/` so the `<select id="...">` matches the `FILTER_CONTEXT_*` key.
3. Use the shared filter helpers (e.g. `attachDatatableFilters`, `buildRengineDatatableAjaxData`); do not duplicate filter logic.

---

## API filter reference

For the list of endpoints, query parameter names, and semantics (e.g. `filter_organization`, `filter_status`, `filter_target`), see [DataTables API filters](ref-datatables-api-filters).
