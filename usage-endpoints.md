# 🔗 Endpoints in scan results

**Endpoints** are discovered **HTTP(S) URLs** for a scan (e.g. from httpx-style probing): status, title, technologies, timing, optional screenshot paths, and links back to a **Subdomain** and/or **IpAddress** when the toolchain provides them. They complement the **Subdomains** tab (hostname-centric view).

---

## Where endpoints appear

- **Scan detail** → **Endpoints** (under the **Endpoints** dropdown): **All Endpoints** plus, when the scan used **GF / pattern** workflows, shortcuts filtered by **pattern name** with live counts.
- **Target summary** and other endpoint tables reuse the same DataTable patterns where the UI exposes them.

The scan **Home** summary shows total endpoint count and **alive** endpoints when the backend supplies those metrics.

---

## Scan detail: Endpoints tab

The table is a **server-side DataTable**. Typical sortable dimensions include **URL**, **HTTP status**, **page title**, **GF / matched patterns**, **content type**, **content length**, **technologies**, **web server**, **response time** (exact set may vary with column visibility).

### Search and filters

- **Filter box** + **Search**: supports an **advanced** syntax (`field=value`, `!=`, comparisons, `AND` / `OR`, grouping). Use **Build filter** to compose clauses safely; avoid raw `&` inside values that end up in URLs.
- **Column visibility** (funnel icon): toggle HTTP status, page title, tags, content type, length, response time, screenshot column, etc.
- **Row grouping** (layout icon): none, by **Page Title**, or by **HTTP Status**.

### Downloads

Use the **download** menu to export **all endpoints** for the scan, and—when applicable—endpoints matching a **specific GF pattern**. **Interesting endpoints** export is available from the same scan UI where that action is exposed.

### Cross-links

From the **[IP addresses (scan results)](usage-ip-addresses)** tab, **Jump to Endpoints** pre-fills the endpoint filter with an IP string so you can inspect services on that host.

---

## API and integrators

- **DataTables list**: `GET /api/listEndpoints/` with `scan_id` (and related context as used by the template).
- **Plain / aggregated query**: `GET /api/queryEndpoints/` with scan or target context.

See [DataTables API filters](ref-datatables-api-filters) for shared filter parameter names where the endpoint table participates in filter payloads.

---

## See also

- [Subdomains (scan results)](usage-subdomains)
- [IP addresses (scan results)](usage-ip-addresses)
- [Interesting Lookup](usage-interesting) (interesting endpoints and subdomains)
- [Scanning targets](usage-scan-target)
- [API reference](ref-api-reference)
