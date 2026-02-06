# 🎯 Targets in reNgine-ng

**Target** could be a domain or a subdomain, that you wish to perform recon. Having a target is a must and a basic requirement to run any scan.

To add the **Target**, navigate to the top navigation menu and click on **Targets**.

![](static/usage/targets.png)

Too add the targets click on **Add Targets** button.

You have 3 options to add the Targets,

- [Adding Individual targets](#adding-individual-targets)
- [Resolve Domains from IP or CIDRs](#resolve-domain-from-ip-or-cidrs)
- [Adding Multiple targets](#adding-multiple-targets)
- [Import via Files](#import-via-targets)

### ➕ Adding Individual Targets

This allows you to add single Individual targets.

![](static/usage/addindividual.png)


## ❓ What is team handle?

> [!CAUTION]
> Team handle is used to automatically report vulnerability to a program on hackerone. This is the identifier of the program.
> Also can be identified by the URL hackerone.com/team_handle, **Use this only if you want to report the vulnerability to Hackerone.** [More information on how to use automatic vulnerability reporting can be found here.](hackerone)


## 🌐 Resolve Domains from IP or CIDRs

This feature allows you to discover domains and hostnames from IP addresses or CIDR ranges, then verify which hosts are actually alive through ping checks.

### 1️⃣ Step 1: DNS Discovery

Enter an IP address or CIDR range (e.g., `192.168.1.1` or `192.168.1.0/24`) in the IP Address field. The **DNS Discovery** button will automatically enable when you enter a valid IP format.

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

reNgine-ng provides the ability to import multiple targets.

> [!TIP]
> "File extension support"
> reNgine-ng currently supports importing targets only from **.txt** and **.csv** files.

### 📄 Importing Targets from txt file

Please note that the txt file must only contain domain names or subdomain names. Any other format will be rejected by reNgine-ng.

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

reNgine-ng also provides an option to import targets from a csv file. The csv file contents must be in the form of

**domain/subdomain_name,Description**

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
