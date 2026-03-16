# 🏢 Organization tagging on reNgine-ng

reNgine-ng supports tagging multiple targets to an organization. This allows you to initiate the scan for all targets at once, filter the scan results, and set **organization-level scan parameters** (threads, rate limit, proxy, Secator profiles, etc.) in the **Advanced configuration** (Scan parameters) block; these apply as defaults to all targets in that organization. Scope and target can override them; profiles are merged **per category** (only the same category overrides). See [Scan parameters](usage-scan-params).

You can create **Scopes** to group targets within an organization and define shared scan parameters (and optionally assign workers) for that group—e.g. a bug bounty program or an engagement. See [Scopes](usage-scope).


### Organization Dashboard

Each organization has a **dashboard** that gives a single view of its scopes, targets, findings, and recent activity. All data is restricted to targets belonging to that organization (direct targets plus targets via scopes).

**How to open the dashboard**

- From **Organization** → list: click the organization **name** or the **Dashboard** button (home icon) in the Action column.
- URL pattern: `/<project_slug>/organization/<organization_id>/dashboard/`.

**Dashboard contents**

- **Summary cards**: Scopes count, Targets count, Subdomains (with alive count), Endpoints (with alive count), Vulnerabilities (by severity: Critical, High, Medium, Low, Info, Unknown), Scans count, Subscans count. Cards link to the corresponding list or scan history pages.
- **Scopes table**: Lists scopes of the organization (name, type, target count) with a link to each scope detail. If there are no scopes, a link to add one is shown.
- **Activity feed**: Last scan activities (initiated, completed, aborted) for the organization’s targets, with target and scan links and relative time.
- **Vulnerability feed**: Recent vulnerabilities for the organization’s targets, ordered by severity (Critical first) then date, with links to the scan and relative time.

When the project has several organizations, a **Switch organization** dropdown and an **All organizations** link are shown at the top of the dashboard.


### Adding Organization

To add the Organization, navigate to the top navigation menu and click on **Organization** and then click on **Add Organization** button.

Name your organization, description is an optional parameter.

You can set **scan parameters** (threads, rate limit, proxy, Secator profiles, etc.) in the **Advanced configuration** block; they apply as defaults for all targets in the organization. Scope and target overrides, and profile merge by category, are described in [Scan parameters](usage-scan-params).

Choose as many targets as you need to add to the organization.

![](static/usage/org_add.png)


### Initiating Scan on Organization

You can also initiate the scan on organization. This means, the scan will be performed on all targets tagged to the organization.

![](static/usage/org_start_scan.png)

### Scheduling Scan for an Organization

You can also schedule the scan on organization by clicking on the **Schedule Scan** button from Action column.

![](static/usage/org_schedule.png)


### Filtering Targets and Scan based on Organization

On both Scan History and Targets pages, you will find a **Filter button** on top left corner of the page. You can filter scans or targets based on organization.

![](static/usage/org_filter.png)
