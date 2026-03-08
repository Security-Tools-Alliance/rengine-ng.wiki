# 🏢 Organization tagging on reNgine-ng

reNgine-ng supports tagging multiple targets to an organization. This allows you to initiate the scan for all targets at once, filter the scan results, and set **organization-level scan parameters** (threads, rate limit, proxy, Secator profiles, etc.) that apply as defaults to all targets in that organization. Scope and target can override these; see [Scan parameters](usage-scan-params).

You can create **Scopes** to group targets within an organization and define shared scan parameters (and optionally assign workers) for that group—e.g. a bug bounty program or an engagement. See [Scopes](usage-scope).


### Adding Organization

To add the Organization, navigate to the top navigation menu and click on **Organization** and then click on **Add Organization** button.

Name your organization, description is an optional parameter.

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
