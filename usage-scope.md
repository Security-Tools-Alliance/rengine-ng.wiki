# 🎯 Scopes in reNgine-ng

A **Scope** groups targets within an **organization** and lets you define shared scan parameters (threads, rate limit, proxy, profiles, etc.) and optionally assign **workers**. Use scopes for a bug bounty program, an engagement (internal, external, OSINT, red team), or any logical grouping. The effective scan parameters for a target are resolved from organization → scope → target; see [Scan parameters](usage-scan-params).

## 📍 Where to find Scopes

Go to **Targets** (top menu) → **Scopes**. From there you can list scopes, add a new one, or open a scope to edit it or view its detail.

![](static/usage/scope_list.png)

## Add a scope

Click **Add New Scope**. You will need:

- **Organization** — the organization this scope belongs to (create one first from [Organization](usage-organization)).
- **Name** — a label for the scope (e.g. "Q1 Bug Bounty", "External Pentest").
- **Scope type** — Bug Bounty Program, Internal Engagement, External Engagement, OSINT Engagement, Red Team Engagement, or Other Engagement.
- **Start date / End date** — optional.
- **Description** — optional.
- **Targets** — select the targets that belong to this scope.
- **Scan parameters** — optional overrides (threads, rate limit, proxy, profiles, etc.) that apply to all targets in this scope unless overridden at target or scan level.
- **Allow Local worker** — when checked, the reNgine server (Local) is in the allowed workers list for this scope. Uncheck to restrict scans to remote workers only.
- **Workers** — list of **allowed** remote Secator workers. Together with **Allow Local worker**, this defines the only workers that can be chosen in the **Run on worker** dropdown for targets in this scope. See [Secator Workers](usage-worker).
- **Default worker** — when the scope has **two or more** allowed options (Local + at least one remote, or several remote workers), you can choose which worker is pre-selected by default in the scan form. If not set, Local is used as the default.

**Allowed list rules:**
- **No workers** (Allow Local unchecked and no remote workers): the system still uses **Local only** so that scans can run; the dropdown shows only Local.
- **One allowed option** (Local only or a single remote worker): that option is automatically selected and the dropdown shows only that choice.
- **Two or more options**: the **Default worker** field appears; the chosen default is shown in Effective params and pre-selected when starting a scan.

On **Scope add** and **Scope update**, when you change **Allow Local worker** or the **Workers** multi-select, the **Run on worker** dropdown in Advanced config updates in real time. The **Default worker** row is shown or hidden depending on whether there are at least two allowed options.

![](static/usage/scope_add.png)

After saving, the scope appears in the list. You can edit it or open its detail page to see targets and effective parameters.

## Delete a scope

From **Targets** → **Scopes**, the scope list has an **Actions** column with a **Delete** button (trash icon) on each row. Click it and confirm; the scope is then permanently removed. Targets that were in the scope are **not** deleted—only their association to that scope is removed. Scan parameters and worker rules defined on the scope are no longer applied to those targets.

## Scope and scan parameters

Scan parameters set on a scope act as defaults for every target in that scope. Targets and the scan launch form can override them. See [Scan parameters](usage-scan-params) for the full hierarchy (organization → scope → target → launch override).

## Related

- [Targets](usage-targets) — add and manage targets (hostname, IP, URL, etc.).
- [Organization](usage-organization) — tag targets to organizations and set organization-level defaults.
- [Scan parameters](usage-scan-params) — how parameters are merged.
- [Secator Workers](usage-worker) — assign workers to a scope or choose one when starting a scan.
