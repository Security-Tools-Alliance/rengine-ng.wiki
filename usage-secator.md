# 🔧 Secator Integration

reNgine-ng 3.0+ uses **Secator** as the main scan engine. You choose a **runner** (workflow, tasks, or scan), optional **profiles**, and targets; results are saved automatically in reNgine-ng. Profiles adapt behaviour in four ways: **general** (passive, active, full), **speed** (polite, paranoid, aggressive, insane), **evasion** (stealth, sneaky, tor), and **network** (all_ports, http_headless, http_record). Details in [Performance profiles](#-performance-profiles) below. Profiles and other scan options (threads, rate limit, proxy, etc.) can also be set at **Organization**, **Scope**, or **Target** level and overridden when launching a scan; see [Scan parameters](usage-scan-params).

## ❓ What is Secator?

Secator orchestrates reconnaissance tools and handles execution order, distribution (Celery), and integration with reNgine-ng. You configure **execution mode**, **workflows or tasks**, and **profiles** (general, speed, evasion, network); no need to edit code. To run scans on remote hosts (VPS, internal network), see [Secator Workers](usage-worker).

## ▶️ Execution modes

When you start a scan ([Quick Scan](usage-scan-target#quick-scan) or from **Scan Engine** → **Scans**), you pick one of three modes. **Workflows** and **scans** launch **tasks** (individual tools such as subfinder, naabu, nuclei); you either choose a workflow/scan that runs a predefined set of tasks, or you pick the tasks yourself.

| Mode | What you choose | Use when |
|------|-----------------|----------|
| **Workflow** | A predefined workflow (e.g. subdomain_recon, url_crawl) | You want a single pipeline step; the workflow runs its tasks |
| **Tasks** | A set of individual tools (e.g. subfinder, httpx, nuclei) | You want to combine specific tools yourself |
| **Scan** | A built-in scan (e.g. subdomain, host, url) | You want a full chain of workflows; each workflow runs its tasks |

![](static/usage/secator_choose_runner_and_profiles.png)

## 📋 Built-in workflows and scans

Secator provides workflows (`secator/configs/workflows/`) and scans (`secator/configs/scans/`). **Scans** run several **workflows** in sequence; each **workflow** launches a set of **tasks** (tools such as subfinder, httpx, naabu, nuclei).

**Workflows**

| Workflow | Purpose |
|----------|---------|
| 🌐 `subdomain_recon` | Subdomain discovery |
| 🔓 `host_recon` | Host and port reconnaissance |
| 🔗 `url_crawl` | URL crawling |
| 🛡️ `url_vuln` | URL vulnerability scanning |
| 📁 `url_dirsearch` | Directory and file discovery |
| 🔍 `domain_recon` | Domain recon (WHOIS, DNS, WAF, SSL) |
| 📝 `wordpress` | WordPress-focused scan |

**Scans**

| Scan | Purpose |
|------|---------|
| 🌐 `subdomain` | Subdomain → host recon → URL crawl → vuln scan |
| 🔓 `host` | Host recon → URL crawl → vuln scan |
| 🌍 `domain` | Domain recon → subdomain → host → URL → vuln |
| 🔗 `url` | URL crawl → fuzz → vuln scan |
| 📡 `network` | CIDR recon → host recon → URL crawl → vuln (internal network) |

**Tasks** (by category, from `secator/tasks/`)

Tasks are the individual tools run by workflows. Grouped by main tag/category:

| Category | Tasks |
|----------|-------|
| 🌐 Recon (DNS, subdomain) | `subfinder`, `dnsx`, `testssl` |
| 🔓 Recon (port, host) | `naabu`, `nmap` |
| 📡 Recon (IP, user) | `arpscan`, `maigret` |
| 🔗 URL (crawl) | `katana`, `gospider`, `gau`, `xurlfind3r`, `cariddi` |
| 🖥️ URL (probe) | `httpx` |
| 📁 URL (fuzz, params) | `ffuf`, `feroxbuster`, `dirsearch`, `dalfox`, `x8` |
| 🏷️ Pattern / tag | `gf`, `urlfinder` |
| 🛡️ Vulnerability | `nuclei`, `wpscan`, `trivy`, `bbot`, `search_vulns` |
| 🔍 WAF / domain | `wafw00f`, `jswhois` |
| 🔐 SSH / exploit | `sshaudit`, `searchsploit` |

Custom workflows (YAML) can be added via **Scan Engine** → **Workflows** for advanced use.

![](static/usage/secator_scan_engine_scans.png)

## 🔄 Built-in vs custom definitions (CLI load)

- **Built-in** profiles, workflows, and scans are loaded from the **Secator** package and from **ship-time YAML** under `web/config/` (e.g. `config/profiles/`) when you run `make secator-load` or `load_secator_all` / `load_profiles`, `load_workflows`, `load_scans`.
- **Custom** profiles, workflows, and scans are **created and edited in the web UI** (Scan Engine). The management commands’ `--custom-only` option does **not** import custom rows from an extra on-disk tree; it documents that custom entities are UI-only while the command still completes (built-in load follows the other flags).

For operator-facing Make targets, see [Make and commands](ref-make) (Secator section).

## ⚙️ Performance profiles

Profiles shipped with Secator (`secator/configs/profiles/`) and reNgine-ng `config/profiles` are grouped in four categories when presented in the UI. Choose the ones that match your environment when configuring a scan.

**General** — mode of operation

| Profile | Use case |
|---------|----------|
| 📡 `passive` | Passive scanning only (no requests to targets) |
| 🎯 `active` | Active scanning only (no passive sources used) |
| 🔥 `full` | Activate all optional features (headless, screenshots, nuclei, brute, etc.) |

**Speed** — rate and load

| Profile | Use case |
|---------|----------|
| 🐢 `polite` | Avoid overloading network |
| 🥷 `paranoid` | Maximum stealth (low rate, high delay) |
| ⚡ `aggressive` | Internal networks or time-sensitive scans, no rate limiting |
| 🚀 `insane` | Local LAN or stress scanning (maximum throughput) |

**Evasion** — stealth and anonymity

| Profile | Use case |
|---------|----------|
| 🔇 `stealth` | Stealth scan (e.g. TCP SYN) |
| 🧩 `sneaky` | IDS/IPS evasion, sensitive networks (fragmentation) |
| 🧅 `tor` | Anonymous scan using Tor network |

**Network** — scope and HTTP behaviour

| Profile | Use case |
|---------|----------|
| 🌐 `all_ports` | Scan all ports |
| 🖥️ `http_headless` | Headless HTTP requests (browser engine) |
| 📸 `http_record` | Record HTTP requests/responses and take screenshots |

## 🖥️ Using the interface

1. **Create or choose a scan**: **Scan Engine** → **Scans** → Add or select a Secator scan (workflow, tasks, or scan type).
2. **Set profiles**: Optionally select speed and stealth.
3. **Run**: From [targets](usage-scan-target#quick-scan), start a **Quick Scan** and pick your Secator runner; the scan runs via Celery and results appear in reNgine-ng.

![](static/usage/secator_using_interface.png)

## 📊 Monitoring and results

- **Scan History** and **Scan Activity**: Status and progress in real time.
- **Stopping a scan**: You can abort a running scan (or subscan) from the UI. This works for scans running on the local server and for scans running on a [remote worker](usage-worker). For scans on a worker, reNgine-ng runs the same Secator revoke mechanism on the worker via the script in the container.

![](static/usage/secator_scan_history.png)

- **Realtime Logs**: **View Results** → **Logs** for details.

![](static/usage/secator_scan_logs.png)


Results are written automatically into reNgine-ng: subdomains, endpoints, vulnerabilities, ports, technologies.

## 🔄 Migration from legacy scan engines

If you used the legacy YAML scan engine, map your old scan phases to **Secator workflows** (`secator/configs/workflows/`). Scans (e.g. `subdomain`, `host`, `url`) chain several workflows.

| Legacy phase / engine | Secator workflow | What it does |
|------------------------|------------------|--------------|
| 🌐 Subdomain discovery | `subdomain_recon` | Subdomain discovery (passive/active, DNS, optional brute, probe, takeover check) |
| 🔓 Port scan | `host_recon` | Open ports (naabu, nmap), services, HTTP probe, optional nuclei |
| 🔗 Fetch URLs / crawl | `url_crawl` | URL discovery (katana, gospider, gau, xurlfind3r, etc.) |
| 📁 Directory / file fuzzing | `url_dirsearch` | Directory and file discovery (ffuf, katana) |
| 🛡️ Vulnerability scan | `url_vuln` | URL vuln scan (gf patterns, dalfox, nuclei) |
| 🔍 WAF detection | `domain_recon` | Domain recon including wafw00f |
| 📸 Screenshots / record | — | Use profile `http_record` with workflows that probe HTTP |

**Secator scans** (in `secator/configs/scans/`) combine workflows: e.g. **subdomain** runs `subdomain_recon` → `host_recon` → `url_crawl` → `url_vuln`; **host** runs `host_recon` → `url_crawl` → `url_vuln`; **domain** uses `domain_recon`. Prefer these or the workflow list above when creating new scans in reNgine-ng.

See [Legacy Scan Engine](usage-scan-engine) for reference only; new scans should use Secator.

## 📚 Further resources

- [Secator documentation](https://docs.freelabz.com/)
- [Scan parameters](usage-scan-params) — configure profiles and options at org/scope/target and at scan launch
- [Secator Subscan](usage-secator-subscan) — run workflows or tasks on selected subdomains
- [Scanning targets](usage-scan-target) — Quick Scan and scheduling

---

*Secator integration in reNgine-ng 3.0+. For earlier versions, see the legacy documentation.*
