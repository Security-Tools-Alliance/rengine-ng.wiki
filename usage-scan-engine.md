# 🗄️ Deprecated as of v3.0.0

> **Note:** This documentation is deprecated as of reNgine-ng version 3.0.0.
>
> **New architecture:** reNgine-ng now uses **Secator** for all scans.
>
> **Migration:** See the new Secator documentation: [Usage Secator](usage-secator.md)
>
> **Support:** Legacy scan engines are kept for **consultation only**: you can still view old scan results and their engine configuration in the UI, but you **cannot start new scans** with Legacy engines. New scans use Secator only.

---

# 🗄️ Legacy Scan Engine (archived)

This page is kept for users still on reNgine-ng 2.x and for **viewing** historical scan configurations. **New scans in reNgine-ng 3.0+ use Secator.** We encourage you to migrate to 3.0 and use [Usage Secator](usage-secator) for all new scans.

Legacy scan engines remain visible in the UI for **consultation only** (viewing old scan history and details). They are not offered when starting new scans. Minimal compatibility is maintained so that existing Legacy scan results continue to display correctly. For task mapping from legacy to Secator: `subdomain_discovery` → subfinder, `port_scan` → naabu, `fetch_url` → httpx, `dir_file_fuzz` → ffuf, `vulnerability_scan` → nuclei, `screenshot` → aquatone, `waf_detection` → wafw00f. See [Usage Secator](usage-secator.md) for full documentation.
