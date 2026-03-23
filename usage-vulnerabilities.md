# ⚠️ Vulnerabilities in scan results

**Vulnerability** rows store findings from scanners (e.g. **Nuclei** and other integrated sources): severity, URL, template metadata, CVE/CWE tags, optional HackerOne linkage, and triage fields such as **open / closed** status where the UI supports it.

---

## Where vulnerabilities appear

- **Scan detail** → **Vulnerabilities** tab — shown when the scan has **at least one** vulnerability (`total_vulnerability_count > 0`).
- **Target summary** → Vulnerabilities tab for a consolidated target view.

The same **Vulnerability** DataTable column set is shared between these pages (source, type, name, CVSS, severity, URL, description, references, dates, tags, matcher details, etc.—see project `RENGINE_VULN_DATATABLE_COLUMNS` for the canonical list).

---

## Scan detail: Vulnerabilities tab

The table is a **server-side DataTable** with global search, ordering on key columns (e.g. source, name, severity, URL, open status), and **row grouping** options (toolbar): e.g. group by **severity**, **name**, **source**, or **vulnerable URL** depending on what the UI exposes for that table instance.

### Actions

- Per-row **actions** (delete, open references, copy reproducer / curl when present—exact buttons depend on source and permissions).
- **Open / closed** (triage): Toggle **open** vs **closed** on a finding (`open_status`). The UI builds the correct project URL and uses **POST** to `/<project_slug>/vulnerability/toggle/<vulnerability_id>` (session authentication with CSRF, same pattern as other scan pages—not the JSON API key router).
- **Delete** removes the selected finding via API (`action/vulnerability/delete/` with vulnerability id). Bulk flows use the same endpoints where the toolbar provides them.

### Reporting and bug bounty

- Generate or download **vulnerability reports** from the scan/report flows where available (`GET /api/vulnerability/report/` with appropriate scan/target/project context—see [API reference](ref-api-reference)).
- Automatic submission to **HackerOne** for eligible severities is covered in [Automatic Vulnerability Reporting](usage-bug-bounty) (requires API token, team handle, etc.).

---

## API and integrators

- **DataTables list**: `GET /api/listVulnerability/` with scan (or target) context as required by the view.
- **Delete**: `POST /api/action/vulnerability/delete/` with query or body `id` = vulnerability primary key.
- **Aggregates** (dashboards / widgets): endpoints such as `POST /api/fetch/most_vulnerable/` and `POST /api/fetch/most_common_vulnerability/` (project slug, optional `scan_history_id`, `target_id`).

Optional filter query parameters used on vulnerability tables include **`filter_severity`** and **`filter_source`** (see [DataTables API filters](ref-datatables-api-filters)).

---

## See also

- [Endpoints (scan results)](usage-endpoints) (many findings reference an HTTP URL)
- [Subdomains (scan results)](usage-subdomains)
- [Automatic Vulnerability Reporting](usage-bug-bounty)
- [Scanning targets](usage-scan-target)
- [API reference](ref-api-reference)
