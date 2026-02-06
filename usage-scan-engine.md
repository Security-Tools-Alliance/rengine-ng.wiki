# 🗄️ Deprecated as of v3.0.0

> **Note:** This documentation is deprecated as of reNgine-ng version 3.0.0.
>
> **New architecture:** reNgine-ng now uses **Secator** for all scans.
>
> **Migration:** See the new Secator documentation: [Usage Secator](usage-secator.md)
>
> **Support:** Legacy scan engines remain available for backward compatibility but are no longer recommended.

---

# 🗄️ Legacy Scan Engine (archived)

This page is kept for users still on reNgine-ng 2.x and for viewing historical scan configurations. **New scans in reNgine-ng 3.0+ use Secator.** We encourage you to migrate to 3.0 and use [Usage Secator](usage-secator.md) for all new scans.

Legacy scan engines remain visible in the UI for historical scans only; they are not offered when starting new scans. For task mapping from legacy to Secator: `subdomain_discovery` → subfinder, `port_scan` → naabu, `fetch_url` → httpx, `dir_file_fuzz` → ffuf, `vulnerability_scan` → nuclei, `screenshot` → aquatone, `waf_detection` → wafw00f. See [Usage Secator](usage-secator.md) for full documentation.
