# ⚙️ Scan parameters (scan config)

Scan parameters control how Secator runs: concurrency (threads, rate limit), timeouts, retries, proxy, user agent, custom request headers, redirect behaviour, crawl depth, and **profiles** (general, speed, evasion, network). The same set of options can be defined at **Organization**, **Scope**, and **Target** level, and overridden when you **launch a scan**. This page describes the hierarchy and where to configure them.

## 📊 Precedence (priority chain)

When a scan runs, the effective value for each parameter is resolved in this order (highest priority first):

1. **User override** — values set in the scan launch form (Quick Scan or Schedule).
2. **Target** — `scan_config` on the target.
3. **Scope** — `scan_config` on the scope linked to the target (if any).
4. **Organization** — `scan_config` on the organization (if the target belongs to one).
5. **Default** — application defaults (e.g. from settings).

Only keys **present** at a lower level override the level above. If you set only `threads` and `proxy` on a target, all other parameters still come from scope, organization, or defaults.

## Where to configure

| Level | Where in the UI | Use case |
|-------|-----------------|----------|
| **Organization** | **Organization** → Add/Edit organization | Defaults for all targets in that organization. |
| **Scope** | **Scope** → Add/Edit scope | Defaults for all targets in that scope (overrides org). |
| **Target** | **Targets** → Add/Edit target | Per-target overrides (e.g. different proxy or rate limit). |
| **Scan launch** | Quick Scan or Schedule Scan wizard | One-off override for that run (profiles, threads, proxy, etc.). |

On Organization, Scope, and Target forms you get a **Scan parameters** block: scalar options (threads, rate limit, timeout, retries, delay, proxy, user agent, request headers, follow redirect, depth) and **Secator profiles** (general, speed, evasion, network). The same block appears when starting a scan, where it acts as the user override.

## Parameters (scan_config schema)

All four levels share the same schema. Keys:

| Parameter | Type | Description |
|-----------|------|--------------|
| `threads` | integer | Concurrency (e.g. number of parallel tasks). |
| `rate_limit` | integer | Request rate limit. |
| `timeout` | integer | HTTP/timeout in seconds. |
| `retries` | integer | Number of retries. |
| `delay` | float | Delay between requests. |
| `proxy` | string | Proxy URL. |
| `user_agent` | string | User-Agent header. |
| `request_headers` | object | Custom headers as JSON (e.g. `{"X-API-Key": "..."}`). |
| `follow_redirect` | boolean | Whether to follow HTTP redirects. |
| `depth` | integer | Crawl depth. |
| `profiles` | object | Secator profiles per category: `general`, `speed`, `evasion`, `network`. |
| `extra_config` | object | Additional key-value options for Secator. |

Profiles are the same as in [Secator](usage-secator#-performance-profiles): e.g. **general** (passive, active, full), **speed** (polite, paranoid, aggressive, insane), **evasion** (stealth, sneaky, tor), **network** (all_ports, http_headless, http_record).

![](static/usage/scan_params.png)

## Effective parameters display

On Scope and Target pages (and in the scan launch flow), the UI can show **effective** parameters: the value that will be used and its **source** (target, scope, organization, or default). That helps you see what is inherited and what overrides what. The **worker** (Run on worker) is also shown there: it reflects the chosen worker override, the scope’s allowed workers, or "Local" by default. When you change the worker in the form, the effective block updates in real time (AJAX).

![](static/usage/scan_params_effective.png)

## Worker (Run on worker) and scope restriction

The **Run on worker** dropdown in the Scan parameters block (Advanced config) lets you choose **Local** or a remote Secator worker for that run. The list of workers offered is **restricted by the scope’s allowed list**:

- **Scope / Target / Start scan / Subscan**: The scope defines the **allowed workers** via **Allow Local worker** (checkbox) and **Workers** (multi-select of remote workers). The dropdown shows only those options. If the scope has no remote workers and **Allow Local worker** is unchecked, the system still offers **Local only** so scans can run. The **default worker** (shown in Effective params and pre-selected when you open the form) is: no options → Local; one option → that option; two or more → the scope’s **Default worker** setting (or Local if not set).
- **Organization / Target add (no scope)**: All active workers are listed (no restriction).

You cannot select a worker that is not in the scope’s allowed list; the backend ignores invalid `worker_id` and falls back to the scope’s default. If you do not choose a worker when starting a scan, the scope’s default worker is used. See [Secator Workers](usage-worker) and [Scopes](usage-scope).

## Summary

- **One schema** for Organization, Scope, Target, and scan launch.
- **Override by level**: user override → target → scope → organization → default.
- **Configure once** at org or scope for many targets, or **override per target** or **per scan** when needed.
- **Worker (Run on worker)** is restricted by scope: only workers allowed on the scope (or Local) can be chosen; the effective params block shows the effective worker and updates when you change the selection.
- For profile and execution details, see [Secator](usage-secator) and [Scanning targets](usage-scan-target).
