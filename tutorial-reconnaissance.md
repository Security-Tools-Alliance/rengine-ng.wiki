# 🎯 Reconnaissance Tutorial

This tutorial helps you choose **what to run** in reNgine-ng (Secator scans, workflows, tasks, and profiles) based on your use case. For the full list of scans, workflows, and tasks, see [Secator Integration](usage-secator). To start a run: [Targets](usage-targets) → [Quick Scan](usage-scan-target#quick-scan) or schedule; pick a runner and optional profiles.

## 🧭 Reconnaissance workflow (Secator)

In reNgine-ng you run **scans** (full pipeline), **workflows** (one pipeline step), or **tasks** (individual tools). Each run can use **profiles** (e.g. passive, polite, stealth) to adapt to your environment. After a first run, use **subscans** on selected subdomains to go deeper without re-running everything.

```mermaid
flowchart LR
  A[Target] --> B[Choose runner]
  B --> C[Scan or Workflow or Tasks]
  C --> D[Optional profiles]
  D --> E[Run]
  E --> F[Results]
  F --> G[Subscan on selection]
  G --> H[Report]
```

- **Scan**: Full chain (e.g. `subdomain` = subdomain_recon → host_recon → url_crawl → url_vuln). Best when you want a complete pass.
- **Workflow**: One step (e.g. `subdomain_recon`, `url_crawl`, `host_recon`). Best when you want to add or repeat a single phase.
- **Tasks**: Your own tool set. Best when you know exactly which tools to combine.
- **Subscan**: From **Targets → Subdomains** → select subdomains → **Initiate Further Scan** → choose scan, workflow, or tasks. See [Secator Subscan](usage-secator-subscan).

## 📋 What to run by use case

### 🏆 Bug bounty (Internet, external scope)

| Step | What to run | Notes |
|------|-------------|--------|
| 1. First pass | **Scan** `subdomain` | Discovers subdomains, then host recon, URL crawl, vuln scan. Use profile `polite` or `paranoid` to reduce noise and blocking. |
| 2. Optional: passive only | **Workflow** `subdomain_recon` with profile **`passive`** | No direct requests to target; good for strict scope or quick recon. |
| 3. After results | **Subscan** on interesting subdomains | **Workflow** `url_crawl` or `url_vuln` on web apps; **workflow** `host_recon` on infra; **workflow** `url_dirsearch` for directories. |
| 4. High-value targets | **Subscan** with **workflow** `url_vuln` or **tasks** (e.g. nuclei, dalfox) | After you have a good endpoint list. |

Import subdomains in the Quick Scan wizard if you already have a list; use **Out of scope** to exclude subdomains.

### 🔒 Penetration test (single domain or host)

| Step | What to run | Notes |
|------|-------------|--------|
| 1. Full domain recon | **Scan** `domain` | domain_recon → subdomain_recon → host_recon → url_crawl → url_vuln. |
| 2. Or focus on one host | **Scan** `host` | host_recon → url_crawl → url_vuln. |
| 3. Deeper on subdomains | **Subscan** `host_recon`, `url_crawl`, `url_vuln`, `url_dirsearch` | Choose by finding: ports → host_recon; URLs → url_crawl; vulns → url_vuln; dirs → url_dirsearch. |

Use profiles `polite` or `stealth` on sensitive targets; `aggressive` only where allowed.

### ⚡ Quick assessment (scope already defined)

| Step | What to run | Notes |
|------|-------------|--------|
| 1. You have subdomains | **Quick Scan** with **Import Subdomains** + **Scan** `host` or **Workflow** `host_recon` + `url_crawl` | Skips subdomain discovery; runs host and URL phase on your list. |
| 2. You have a single URL | **Scan** `url` or **Workflow** `url_crawl` + `url_vuln` | URL crawl → fuzz → vuln. |
| 3. Fast check | **Workflow** `domain_recon` | WHOIS, DNS, WAF, SSL only. |

### 📡 Internal network (CIDR, internal scope)

| Step | What to run | Notes |
|------|-------------|--------|
| 1. Full internal pass | **Scan** `network` | CIDR recon → host_recon → url_crawl → url_vuln. Use profile `aggressive` or `insane` if the network allows. |
| 2. After results | **Subscan** on selected hosts/subdomains | Same as pentest: host_recon, url_crawl, url_vuln, url_dirsearch as needed. |

## 🎯 Subscans: when to use which

After an initial scan, go to **Targets → Subdomains**, select subdomains, then **Initiate Further Scan**. Pick a **scan**, **workflow**, or **tasks** that matches what you need:

| Goal | Run (scan / workflow / tasks) |
|------|-------------------------------|
| Ports and services on selected hosts | **Workflow** `host_recon` |
| More URLs/endpoints | **Workflow** `url_crawl` |
| Vulnerability scan on selected | **Workflow** `url_vuln` |
| Directories and files | **Workflow** `url_dirsearch` |
| WAF / domain info | **Workflow** `domain_recon` |
| Full pipeline on selection | **Scan** `subdomain` or `host` |
| Custom tool mix | **Tasks** (e.g. naabu, httpx, nuclei) — see [Secator — Tasks](usage-secator#built-in-workflows-and-scans) |

Same [profiles](usage-secator#performance-profiles) apply (e.g. `polite`, `stealth`, `tor`).

## ⚙️ Profiles: quick guide

Choose profiles when starting a scan or subscan so behaviour fits your context:

| Situation | Suggested profiles |
|------------|--------------------|
| Bug bounty / avoid blocking | `polite`, `paranoid`, or `stealth` |
| No direct requests to target | `passive` (workflows that support it) |
| Internal network / speed matters | `aggressive` or `insane` |
| Anonymity | `tor` |
| Full optional features (screenshots, nuclei, etc.) | `full` |
| All ports | `all_ports` |

Full list and use cases: [Secator — Performance profiles](usage-secator#performance-profiles).

## ✅ Best practices

- **Authorization**: Only scan targets you are allowed to test; document scope.
- **Stealth**: Prefer `polite`, `paranoid`, or `stealth` on external targets; use `aggressive`/`insane` only where acceptable.
- **Iterative**: Run a first scan (e.g. `subdomain` or `domain`), review results, then use subscans on interesting subdomains instead of re-running everything.
- **Import / out of scope**: Use **Import Subdomains** when you have a list; use **Out of scope** to skip subdomains you must not touch.

## 📊 Result analysis and prioritization

- **Screenshots**: Look for login panels, admin UIs, tech stack, error messages.
- **OSINT**: Use gathered data (emails, metadata) for scope and prioritization.
- **Endpoints**: Prioritize `/api/`, `/admin/`, parameter-heavy URLs, upload features.
- **Subscans**: Use port scan on infra, URL crawl on web apps, url_vuln on high-value targets; avoid running every workflow on every subdomain.

For detailed configuration (wordlists, GF/Nuclei, proxy): [Tool configuration](usage-tool-conf), [Wordlists](usage-wordlist). For scheduling and notifications: [Scanning targets](usage-scan-target), [Notifications](usage-notification).
