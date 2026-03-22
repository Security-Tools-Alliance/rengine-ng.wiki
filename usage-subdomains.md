# 📂 Subdomains in scan results

This page describes **Subdomain** rows discovered during a scan—hostnames tied to a **ScanHistory** (and target). It is not the same as **[Targets](usage-targets)** you define before scanning, nor the **[Interesting Lookup](usage-interesting)** keywords (those only flag matching rows).

---

## Where subdomains appear

- **Scan detail** → **Subdomains** tab (primary table for one scan).
- **Target summary** → Subdomains tab (aggregated view for the target).
- Dedicated **Subdomains** views where the app lists subdomain DataTables in project context.

Each subdomain row belongs to **one scan history**; reruns create new rows for that run.

---

## Scan detail: Subdomains tab

The table is a **server-side DataTable** (search, sort, pagination, optional column filters). Typical columns include:

| Area | Examples |
|------|----------|
| **Identity** | Hostname (`name`), default **HTTP URL**, CNAME. |
| **HTTP** | Status, page title, content length, response time, web server, content type. |
| **Assets** | Linked **IP addresses**, **ports**, **technologies**, WAF. |
| **Counts** | Endpoints, vulnerabilities (per severity bucket), directories, subscans, todos. |
| **Flags** | Interesting match, verified, **important** (row highlight when set), discovery sources. |
| **Actions** | Context menu (e.g. toggle important, delete, open tools, start **subscan** where enabled). |

**Row grouping** (toolbar): optional grouping by fields such as **Page Title** or **HTTP Status** to review clusters quickly.

You can **import** extra hostnames when launching a **[Quick Scan](usage-scan-target#quick-scan)** so they are scanned with the run; discovered subdomains still come from tool output and resolution logic.

---

## Relationship to IPs and endpoints

- Resolved IPs are linked on the subdomain row (M2M) and also listed under **[IP addresses (scan results)](usage-ip-addresses)**.
- **Endpoints** are HTTP(S) URLs, often one “default” row per subdomain plus variants; see **[Endpoints (scan results)](usage-endpoints)**.

---

## API and integrators

- **DataTables list** (rich columns): `GET /api/listDatatableSubdomain/` with project / `scan_id` / `target_id` as required by the view (same pattern as other scan tables).
- **Alternate / query-style list**: `GET /api/querySubdomains/` with scan or target context.
- **Toggle important**: `POST /api/toggle/subdomain/important/` with JSON body `subdomain_id`.
- **Delete**: `POST /api/action/subdomain/delete/` with subdomain id (see [API reference](ref-api-reference)).

Optional DataTables filter query parameters for subdomain/endpoint-style tables include `filter_http_status`, `filter_page_title`, `filter_subdomain` (see [DataTables API filters](ref-datatables-api-filters)).

---

## See also

- [IP addresses (scan results)](usage-ip-addresses)
- [Endpoints (scan results)](usage-endpoints)
- [Vulnerabilities (scan results)](usage-vulnerabilities)
- [Secator Subscan](usage-secator-subscan)
- [Scanning targets](usage-scan-target)
- [API reference](ref-api-reference)
