# 🌐 IP addresses in scan results

This page describes how **discovered IP addresses** are stored and used in reNgine-ng after a scan—not to be confused with adding an **[IP Address target](usage-targets#target-types-tabs)** before you scan. Targets define *what* you scan; **IpAddress** rows are *findings* linked to a scan (and optionally to subdomains and endpoints).

---

## Where IP addresses come from

- **Subdomain resolution**: When tools resolve hostnames to IPs, those addresses are linked to the corresponding **Subdomain** rows for that scan (many-to-many).
- **Direct IP endpoints**: When the scanned host is a numeric IP (or HTTP discovery targets an IP URL), **EndPoint** rows can reference an **IpAddress** directly. Those IPs appear in the IP table for the scan even if no subdomain name exists for that host.

Counts and lists use **distinct** IPs linked to the scan through either path (subdomains or endpoints).

---

## Scan detail: IP Addresses tab

Open a scan from **Scan History**, then use the **IP Addresses** tab. The same tab content is reused on **Target summary** (aggregated IPs for the target), so behaviour and columns stay consistent.

The table is a **server-side DataTable** (search, sort, pagination). Where enabled, use **Build filter** / advanced search with the **`ips`** context (same mechanism as subdomains, endpoints, and vulnerabilities). Typical columns:

| Column | Meaning |
|--------|---------|
| **Select** | Checkbox for bulk actions (e.g. export). |
| **Address** | IP value; links open **IP details** where available. |
| **Subdomains** | Hostnames linked to this IP in the scan (badges); may be empty for IP-only endpoints. |
| **Ports** | Open ports associated with this IP record. |
| **Alive** | Liveness / reachability flag from discovery. |
| **CDN** | Whether the IP is flagged as CDN infrastructure. |
| **Actions** | Context actions (importance, unlink, jump to endpoints—see below). |

Rows marked **important** are highlighted (same idea as important subdomains).

### Actions

- **Toggle important**: Marks an IP as noteworthy for triage; persisted on the `IpAddress` row. Toolbar options may include filtering to **important** rows only and bulk download where the UI exposes them.
- **Unlink from this scan**: Removes the link between the selected IP(s) and **subdomains that belong to this scan** only. The global `IpAddress` row may remain if it is still used elsewhere. IDs that are not part of this scan are ignored, with a warning in the API response when applicable.
- **Unlink from target** (target summary): Removes the selected IP(s) from the **target** across its scans (stronger than scan-only unlink). Confirm dialogs spell out scope and impact for destructive actions.
- **Show IP details**: Modal or panel with metadata (geo, protocol, reverse DNS, extra fields from tools, etc., when present).
- **Jump to Endpoints**: Switches to the **Endpoints** tab and filters by the IP address string so you can review HTTP services on that host.

---

## Project dashboard and summaries

Scan history and project views can show **IP counts** (total / alive style metrics) derived from the same rules as the scan IP list, so numbers stay consistent with the **IP Addresses** tab for a given scan.

### Backfilling `alive` from HTTP evidence (operators)

If you need to align **`IpAddress.alive`** with HTTP probing results after the fact, the web container can run:

```bash
poetry run python3 manage.py sync_ip_alive_from_http
poetry run python3 manage.py sync_ip_alive_from_http --scan-history <scan_history_id>
```

The command sets **`alive=True`** when subdomain or endpoint data shows HTTP evidence for an IP linked to the scan; it does **not** force `alive=False`. Omit `--scan-history` to process every `ScanHistory` row (can be heavy on large databases).

---

## Secator and IP-only hosts

For **literal IP hosts**, reNgine-ng does **not** create a fake **Subdomain** row with the IP as a name. Discovery still attaches **IpAddress** and **EndPoint** data where the toolchain provides it. Some Secator tasks are **hostname-oriented**; activity may show **Skipped** when the target type does not match—this is expected and does not necessarily mean the whole scan failed.

---

## API and integrators

- **List / DataTables** (scan or target context): `GET /api/queryIps/` with `scan_id` and/or `target_id`, optional `port`; use DataTables `start`, `length`, and `search[value]` for server-side mode. Plain JSON list without pagination params returns `{"ips": [...]}`.
- **IP details**: `GET /api/queryIp/` (see [API reference](ref-api-reference)).
- **Toggle important**: `POST /api/toggle/ip/important/` with JSON body `ip_address_id`.
- **Unlink from scan**: `POST /api/action/scan/unlink_ips/` with `scan_history_id` and `ip_address_ids` (array or JSON-encoded list of positive integers).
- **Unlink from target**: `POST /api/action/target/unlink_ips/` with `target_id` and `ip_address_ids` (same ID list conventions).
- **Advanced search** (fields / validate / values): `context=ips` — see [API reference](ref-api-reference#advanced-datatable-search-subdomains-endpoints-vulnerabilities-ips).
- **CIDR / batch ping tools** (Add Target flow, not the scan IP tab): `GET`/`POST /api/tools/cidr_discovery/`, `POST` + polling `GET /api/tools/ping_hosts_v2/` — see [API reference](ref-api-reference#9-tools-csrf-domain-history-gf-llm-ollama).

The registered route `GET /api/listIps/` uses a different view (`IpAddressViewSet`) for alternate listing; the **scan detail UI** uses **`queryIps/`** for the IP tab.

For developer-facing centralization (metrics, validators, API XOR helpers), see [Concepts and centralizations (3.0)](dev-concepts-3.0#ip-addresses-and-scan-membership-30).

---

## See also

- [Subdomains (scan results)](usage-subdomains)
- [Endpoints (scan results)](usage-endpoints)
- [Vulnerabilities (scan results)](usage-vulnerabilities)
- [Targets](usage-targets) — defining IP/CIDR targets before a scan
- [Scanning targets](usage-scan-target) — launching scans and status
- [DataTables API filters](ref-datatables-api-filters) — filter parameters for other list endpoints
- [API reference](ref-api-reference) — full route list
