# 🎯 Targets in reNgine-ng

A **Target** is any scannable entity you want to run recon on: a hostname, an IP or CIDR range, a URL, an organization name, a username, a filename, a slug, or a generic string. Having at least one target is required to run a scan. Domains and subdomains discovered by scans are **results** (findings) linked to the target via scan history—they are not targets themselves. You can group targets in [Scopes](usage-scope) and tag them to [Organizations](usage-organization). Each target can have optional **scan parameters** (in the **Advanced configuration** block: threads, rate limit, proxy, profiles, etc.) that override scope and organization defaults; profiles are merged by category. See [Scan parameters](usage-scan-params).

To manage targets, go to the top menu **Targets** → **Targets**, then click **Add Targets**.

On the **Targets** list (DataTable), you can filter by **organization**, **scope**, and **scan presence** (targets with or without scan history). Rows include **IP metrics** for the target: counts of distinct discovered **IP addresses** linked to that target’s scans and how many are marked **alive**, so you can compare surface at a glance without opening each scan.

![](static/usage/targets.png)

You can add targets in several ways:

- [Target types (tabs)](#target-types-tabs) — Hostname, IP, CIDR, URL, Organization, Username, Filename, Slug, String
- [Adding Individual targets](#adding-individual-targets)
- [Resolve from IP or CIDR](#resolve-domain-from-ip-or-cidrs)
- [Adding Multiple targets](#adding-multiple-targets)
- [Import via Files](#import-via-targets)

### Target types (tabs)

On the **Add Target** page, use the tabs to choose the type of target you are adding:

| Tab | Use for |
|-----|--------|
| **Hostname** | Domain or hostname (e.g. `example.com`, `api.example.com`). |
| **IP Address** | Single IP. |
| **CIDR** | IP range in CIDR notation (e.g. `192.168.1.0/24`). |

> [!TIP]
> **Discovered IPs after a scan** (IP tab on scan detail, counts, unlink from scan, important flag) are documented in [IP addresses (scan results)](usage-ip-addresses)—that is separate from choosing the **IP Address** tab here when *adding* a target.
| **URL** | Full URL (e.g. `https://example.com/path`). |
| **Organization** | Organization name (for OSINT or similar). |
| **Username** | Username (e.g. for social or credential checks). |
| **Filename** | Filename. |
| **Slug** | Slug identifier. |
| **String** | Arbitrary string. |
| **Import** | Bulk import from a text file or CSV (see [Import via Files](#importing-targets)). |

Each tab has a field for the value; description and team handle (HackerOne) are optional. The import creates **targets** of the appropriate type (e.g. hostname for domain-like lines in a file).

![](static/usage/target_add.png)


## ❓ What is team handle?

> [!CAUTION]
> Team handle is used to automatically report vulnerability to a program on hackerone. This is the identifier of the program.
> Also can be identified by the URL hackerone.com/team_handle, **Use this only if you want to report the vulnerability to Hackerone.** [More information on how to use automatic vulnerability reporting can be found here.](hackerone)


## 🌐 Resolve Domains from IP or CIDRs

This feature allows you to discover domains and hostnames from IP addresses or CIDR ranges, then verify which hosts are actually alive through ping checks.

### 1️⃣ Step 1: DNS Discovery

Enter an IP address or CIDR range (e.g., `192.168.1.1` or `192.168.1.0/24`) in the IP Address field. The **DNS Discovery** button will automatically enable when you enter a valid IP format.

> [!TIP]
> **Integrators:** the page uses `GET` or `POST /api/tools/cidr_discovery/` (optional `dns_servers`, `use_system_fallback`, `scan_id`) and, for alive checks, `POST /api/tools/ping_hosts_v2/` followed by polling `GET /api/tools/ping_hosts_v2/?task_id=...`. See [API reference](ref-api-reference#9-tools-csrf-domain-history-gf-llm-ollama).

![](static/usage/add_IP_add.png)

Click **DNS Discovery** to start the reverse DNS resolution process. This will:
- Resolve IP addresses to hostnames using reverse DNS (PTR records)
- Extract root domains from discovered hostnames
- Display real-time progress in the scan logs
- Show discovered domains, hostnames, and IP addresses

![](static/usage/add_IP_progress_DNS_check.png)

### 2️⃣ Step 2: Check Alive Hosts

After DNS discovery completes, the **Check Alive Hosts** button will appear. Click it to perform ping checks on all discovered hosts to determine which ones are actually alive.

![](static/usage/add_IP_progress_ping_check.png)

The ping check will:
- Test connectivity to each discovered host
- Update host status (alive/dead) in real-time
- Provide granular progress updates
- Show final results with alive host count

### 3️⃣ Step 3: Select and Import

Once both DNS discovery and ping checks are complete, you can select which hosts to import as targets:

- **Select All Domains**: Import all discovered root domains
- **Select All Hostnames**: Import all discovered hostnames
- **Select All IPs**: Import all IP addresses
- **Select All Alive**: Import only hosts that responded to ping

![](static/usage/add_IP_finished.png)

### 4️⃣ Step 4: Grouped Target Creation

After selecting the desired hosts, click **Add Multiple Targets** to create a grouped target structure:

- **Main Target**: The target name you entered in the main target field becomes the primary target
- **Subdomains**: All selected hosts (domains, hostnames, IPs) are automatically added as subdomains under the main target
- **Deduplication**: Duplicate hostnames are automatically removed to prevent redundancy
- **Host Status**: The alive/dead status from ping checks is preserved for each subdomain

This approach allows you to:
- Organize all discovered hosts under a single target for easier management
- Maintain the relationship between the IP range and discovered hosts
- Keep track of host connectivity status for each subdomain
- Run scans on the main target that will include all discovered subdomains

### ✨ Features

- **Real-time Progress**: WebSocket-based progress updates with detailed scan logs
- **Parallel Processing**: Fast DNS resolution and ping checks using Celery workers
- **Smart Chunking**: Optimized processing for large IP ranges
- **Host Status**: Visual indicators (🟢 alive, 🔴 dead) for each discovered host
- **Domain Extraction**: Automatic extraction of root domains from hostnames
- **Tooltip Guidance**: Helpful tooltips when the DNS Discovery button is disabled

### 📄 Supported Formats

- **Single IP**: `192.168.1.1`
- **CIDR Ranges**: `192.168.1.0/24`, `10.0.0.0/8`
- **Custom DNS Servers**: Optional custom DNS servers for resolution
- **System DNS Fallback**: Automatic fallback to system DNS if custom DNS fails

## 📋 Adding Multiple Targets

This feature allows you to add multiple targets at once. But remember that the description and team_handle, if used, will be applied to all the targets.

![](static/usage/addmul.png)


## 📥 Importing Targets

reNgine-ng lets you import multiple **targets** from a file (each line or row becomes a target). Supported formats: **.txt** and **.csv**.

### 📄 Importing Targets from txt file

The txt file should contain one hostname or domain per line (no URLs or paths). Each line is added as a target of type hostname.

> [!NOTE]
> "Supported txt Format"
> ```
> hackerone.com
> docs.hackerone.com
> example.com
> ```

> [!CAUTION]
> "UnSupported txt Format"
> 
> ```
> https://hackerone.com
> https://docs.hackerone.com
> example.com/docs
> ```

### 📊 Importing Targets from csv file

Use a CSV file with columns: target value (hostname/domain) and optional description. Each row creates one target.

> [!TIP]
> Having description is optional in csv format.

> [!NOTE]
>  "Supported CSV Format"
> ```
> hackerone.com
> docs.hackerone.com, Hackerone Docs
> nepal.gov.np, Nepal Government Bug Bounty
> ```

> [!CAUTION]
>  "UnSupported CSV Format"
> ```
> https://hackerone.com, Hackerone, Target
> https://docs.hackerone.com
> ```
