# Scopes in reNgine-ng

A **Scope** groups targets within an **organization** and lets you define shared scan parameters (threads, rate limit, proxy, profiles, etc.) and optionally assign **workers**. Use scopes for a bug bounty program, an engagement (internal, external, OSINT, red team), or any logical grouping. The effective scan parameters for a target are resolved from organization → scope → target; see [Scan parameters](usage-scan-params).

## Where to find Scopes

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
- **Workers** — optional list of Secator workers to use for scans in this scope (see [Secator Workers](usage-worker)).

![](static/usage/scope_add.png)

After saving, the scope appears in the list. You can edit it or open its detail page to see targets and effective parameters.

## Scope and scan parameters

Scan parameters set on a scope act as defaults for every target in that scope. Targets and the scan launch form can override them. See [Scan parameters](usage-scan-params) for the full hierarchy (organization → scope → target → launch override).

## Related

- [Targets](usage-targets) — add and manage targets (hostname, IP, URL, etc.).
- [Organization](usage-organization) — tag targets to organizations and set organization-level defaults.
- [Scan parameters](usage-scan-params) — how parameters are merged.
- [Secator Workers](usage-worker) — assign workers to a scope or choose one when starting a scan.
