# 🎯 Scopes in reNgine-ng

A **Scope** groups targets within an **organization** and lets you define shared scan parameters (threads, rate limit, proxy, profiles, etc.) and optionally assign **workers**. Use scopes for a bug bounty program, an engagement (internal, external, OSINT, red team), or any logical grouping. The effective scan parameters for a target are resolved from organization → scope → target; see [Scan parameters](usage-scan-params).

## 📍 Where to find Scopes

Go to **Targets** (top menu) → **Scopes**. From there you can list scopes, add a new one, or open a scope to edit it or view its detail.

On **Scan History** and **Subscan History**, the **Filter by Scope** control restricts rows to scans whose target is linked to the selected scope(s); see [DataTables API filters](ref-datatables-api-filters) (`filter_scope`).

![](static/usage/scope_list.png)

## Add a scope

Click **Add New Scope**. You will need:

- **Organization** — the organization this scope belongs to (create one first from [Organization](usage-organization)).
- **Name** — a label for the scope (e.g. "Q1 Bug Bounty", "External Pentest").
- **Scope type** — Bug Bounty Program, Internal Engagement, External Engagement, OSINT Engagement, Red Team Engagement, or Other Engagement.
- **Start date / End date** — optional.
- **Description** — optional.
- **Targets** — select the targets that belong to this scope.
- **Scan parameters** (Advanced configuration) — optional overrides (threads, rate limit, proxy, profiles, etc.) that apply to all targets in this scope unless overridden at target or scan level. Profiles are merged **per category** with organization and target; see [Scan parameters](usage-scan-params) for profile merge rules and the **Current effective values** display.
- **Allow Local worker** — when checked, the reNgine server (Local) is in the allowed workers list for this scope. Uncheck to restrict scans to remote workers only.
- **Workers** — list of **allowed** remote Secator workers. Together with **Allow Local worker**, this defines the only workers that can be chosen in the **Run on worker** dropdown for targets in this scope. See [Secator Workers](usage-worker).
- **Default worker** — when the scope has **two or more** allowed options (Local + at least one remote, or several remote workers), you can choose which worker is pre-selected by default in the scan form. If not set, Local is used as the default.
- **Restrict findings to target** — when checked, only domains and hosts in the allowed set create Domain/Subdomain findings during scans; see [Restrict findings to target](#restrict-findings-to-target).
- **Allowed domains (in addition to target)** — when restriction is on, list extra root domains to allow (one per line).
- **Allowed hosts** — when restriction is on and this list is non-empty, only these exact hostnames and IPs are accepted for findings (one per line). Can be filled automatically via the [Scope normalizer](#scope-normalizer).

**Allowed list rules:**
- **No workers** (Allow Local unchecked and no remote workers): the system still uses **Local only** so that scans can run; the dropdown shows only Local.
- **One allowed option** (Local only or a single remote worker): that option is automatically selected and the dropdown shows only that choice.
- **Two or more options**: the **Default worker** field appears; the chosen default is shown in Effective params and pre-selected when starting a scan.

On **Scope add** and **Scope update**, when you change **Allow Local worker** or the **Workers** multi-select, the **Run on worker** dropdown in Advanced config updates in real time. The **Default worker** row is shown or hidden depending on whether there are at least two allowed options.

![](static/usage/scope_add.png)

After saving, the scope appears in the list. You can edit it or open its detail page to see targets and effective parameters.

## Initiating scan on scope

From **Targets** → **Scopes**, you can start a scan for all targets in a scope by clicking **Start scan** in the Actions column for that scope. The scan launch form uses the scope’s effective parameters (and allowed workers). This is similar to [Initiating Scan on Organization](usage-organization#initiating-scan-on-organization).

## Restrict findings to target

By default, **all** domains and subdomains discovered during a scan (e.g. from WHOIS, ASN, subdomain enumeration) are stored as findings. That can include out-of-scope names — for example a Domain Recon on `2sec.fr` might create Domain/Subdomain records for `bookmyname.com` or `nsa.bookmyname.com` because they appear in WHOIS, even though they are not in scope.

**Restrict findings to target** lets you limit which findings are created when this scope is used for a scan:

- **Checkbox** — When checked, only domains and hosts that belong to the **allowed set** will create Domain or Subdomain findings. Anything else (e.g. a nameserver domain from WHOIS that is not in the list) is ignored and does not create a finding.
- **Allowed domains (in addition to target)** — One domain per line (e.g. `easi-services.fr`, `other.com`). These **root domains** are added to the allowed set. The scan target’s own root domain is always allowed. So for a target `www.example.com`, the allowed set includes `example.com` plus any domains you list here. Any finding whose **registered domain** is in this set is accepted (e.g. `sub.example.com`, `api.easi-services.fr`).
- **Allowed hosts** — Optional. One hostname or IP per line (e.g. `sub.example.com`, `10.0.0.1`). When this list is **non-empty**, the rule becomes stricter: **only** these exact hostnames and IPs are accepted for Subdomain/Domain creation. When it is **empty**, the domain-based rule above applies (any subdomain of the allowed domains and any IP are accepted).

**Domain vs Subdomain and IPs:** Domain findings are never created for a raw IP (only for hostnames with a registered domain). Subdomain findings can be created for IPs (e.g. web servers on IP); when restriction is on and **Allowed hosts** is non-empty, only IPs listed there are accepted.

**Behavior in short:**

| Restrict checked | Allowed hosts   | Effect |
|------------------|-----------------|--------|
| No               | —               | All discoveries create findings (default). |
| Yes              | Empty           | Allowed = target’s root domain + allowed domains. Any subdomain of those and any IP create findings. |
| Yes              | Non-empty       | Only the hostnames and IPs listed in **Allowed hosts** create findings. Domain records are only created for root domains derived from that set (IPs never create Domain records). |

This applies to **all** finding types that create or link to a Domain or Subdomain (WHOIS, ASN, subdomain discovery, endpoints, vulnerabilities, etc.). Use it to keep the asset list aligned with the scope and avoid cluttering the project with out-of-scope domains. The [Scope normalizer](#scope-normalizer) can fill **Allowed hosts** automatically from a raw scope list.

## Scope normalizer

When a client or bug bounty program provides a **raw list of hosts** (domains, subdomains, IPs — often comma- or newline-separated and duplicated), the **Scope normalizer** helps you turn it into a clean scope in one go.

**Where it is:** On the scope add/update form, in the collapsible **Scope normalizer** card above the **Targets** field.

**What it does:**

1. **Parse and deduplicate** — You paste the raw list into the textarea. The normalizer splits on commas and newlines, trims and lowercases, strips trailing ports (e.g. `host:443` or `[::1]:443` → host only), and removes duplicates.
2. **Extract structure** — It derives:
   - **Domain targets** — root domains (e.g. `example.com`, `other.co.uk`) to create or select as **Targets** of type *host*.
   - **IP targets** — valid IPs to create or select as **Targets** of type *IP*.
   - **Allowed hosts** — the full list of hostnames and IPs (normalized, no ports) to use when **Restrict findings to target** is enabled; this list is written into **Allowed hosts** so only these hosts are accepted for Subdomain/Domain findings.
3. **Normalize** — Click **Normalize** to get a preview (counts of domain targets, IP targets, allowed hosts) without changing the form.
4. **Apply to form** — Click **Apply to form** to:
   - Create any missing domain and IP targets in the current project and add them to the scope’s **Targets** selection.
   - Check **Restrict findings to target** and fill **Allowed hosts** with the normalized list (one host per line).

Use this when you receive a long or messy scope list (e.g. from a bug bounty program or client spreadsheet) and want to avoid manual deduplication and target creation. The restriction ensures that only the explicitly allowed hosts produce findings for this scope.

<!-- Screenshot: add your capture as static/usage/scope_normalizer.png -->
![Scope normalizer — paste raw list, then Normalize (preview) or Apply to form (create targets and fill allowed hosts)](static/usage/scope_normalizer.png)

## Delete a scope

From **Targets** → **Scopes**, the scope list has an **Actions** column with a **Delete** button (trash icon) on each row. Click it and confirm; the scope is then permanently removed. Targets that were in the scope are **not** deleted—only their association to that scope is removed. Scan parameters and worker rules defined on the scope are no longer applied to those targets.

## Scope and scan parameters

Scan parameters set on a scope (in the **Advanced configuration** / Scan parameters block) act as defaults for every target in that scope. Targets and the scan launch form can override them. Profiles are merged by category: only the same category overrides (e.g. scope speed replaces org speed; other categories from org are kept). See [Scan parameters](usage-scan-params) for the full hierarchy (organization → scope → target → launch override), profile param inheritance, and the **Current effective values** display.

## Related

- [Targets](usage-targets) — add and manage targets (hostname, IP, URL, etc.).
- [Organization](usage-organization) — tag targets to organizations and set organization-level defaults.
- [Scan parameters](usage-scan-params) — how parameters are merged.
- [Secator Workers](usage-worker) — assign workers to a scope or choose one when starting a scan.
