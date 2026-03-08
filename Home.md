# 🏠 reNgine-ng

![](static/banner-rengine-ng.png)

## 🥷 About reNgine-ng

reNgine-ng is not an ordinary reconnaissance suite; it's a game-changer! We've turbocharged the traditional workflow with groundbreaking features that is sure to ease your reconnaissance game. reNgine-ng redefines the art of reconnaissance with highly configurable scan engines, recon data correlation, continuous monitoring, LLM-powered Vulnerability Analysis (with GPU acceleration), advanced multi-phase workflow orchestration, Project Management and role based access control etc.

🦾&nbsp;&nbsp; reNgine-ng has advanced reconnaissance capabilities, harnessing a range of open-source tools to deliver a comprehensive web application reconnaissance experience. With it's intuitive User Interface, it excels in subdomain discovery, pinpointing IP addresses and open ports, collecting endpoints, conducting directory and file fuzzing, capturing screenshots, and performing vulnerability scans. To summarize, it does end-to-end reconnaissance. With WHOIS identification and WAF detection, it offers deep insights into target domains. Additionally, reNgine-ng also identifies misconfigured S3 buckets and find interesting subdomains and URLS, based on specific keywords to helps you identify your next target, making it an go to tool for efficient reconnaissance.

🗃️&nbsp; &nbsp; Say goodbye to recon data chaos! reNgine-ng seamlessly integrates with a database, providing you with unmatched data correlation and organization. Forgot the hassle of grepping through json, txt or csv files. Plus, our custom query language lets you filter reconnaissance data effortlessly using natural language like operators such as filtering all alive subdomains with `http_status>0` and also filter all subdomains that are alive and has admin in name `http_status>0&name=admin`

🔧&nbsp;&nbsp; reNgine-ng uses **Secator** for scan orchestration: **scans** launch **workflows**, which run modular **tasks**, with **profiles** to tune speed and stealth. You get pre-defined Secator scans and workflows out of the box, plus the ability to run custom workflows and task combinations. This modular approach gives you full control while keeping setup simple and aligning with reNgine-ng's mission of delivering the right reconnaissance data with minimal effort.

💎&nbsp;&nbsp;Subscans: Subscan is a game-changing feature in reNgine-ng, setting it apart as the only open-source tool of its kind to offer this capability. With Subscan, waiting for the entire pipeline to complete is a thing of the past. Now, users can swiftly respond to newfound discoveries during reconnaissance. Whether you've stumbled upon an intriguing subdomain and wish to conduct a focused port scan or want to delve deeper with a vulnerability assessment, reNgine-ng has you covered.

📃&nbsp;&nbsp; PDF Reports: In addition to its robust reconnaissance capabilities, reNgine-ng goes the extra mile by simplifying the report generation process, recognizing the crucial role that PDF reports play in the realm of end-to-end reconnaissance. Users can effortlessly generate and customize PDF reports to suit their exact needs. Whether it's a Full Scan Report, Vulnerability Report, or a concise reconnaissance report, reNgine-ng provides the flexibility to choose the report type that best communicates your findings. Moreover, the level of customization is unparalleled, allowing users to select report colors, fine-tune executive summaries, and even add personalized touches like company names and footers. With LLM integration (supporting both local Ollama models and OpenAI), your reports aren't just a report, with remediation steps, and impacts, you get 360-degree view of the vulnerabilities you've uncovered.

🔖&nbsp; &nbsp; Projects: reNgine-ng lets you organize your web application reconnaissance with distinct project spaces, each tailored to a specific purpose such as personal bug bounty hunting, client engagements, or other specialized recon tasks. Each project has its own dashboard and separated scan results, while Secator scans, workflows, and configuration are shared across projects.

⚙️&nbsp; &nbsp; Roles and Permissions: Assign distinct roles to your team members—Sys Admin, Penetration Tester, and Auditor—each with precisely defined permissions to tailor access and actions within the reNgine-ng ecosystem.

* 🔐 Sys Admin: Sys Admin is a super user that has permission to modify system and scan related configurations, scan engines, create new users, add new tools etc. Super user can initiate scans and subscans effortlessly.

* 🔍 Penetration Tester: Penetration Tester will be allowed to modify and initiate scans and subscans, add or update targets, etc. A penetration tester will not be allowed to modify system configurations.
* 📊 Auditor: Auditor can only view and download the report. An auditor can not change any system or scan related configurations nor can initiate any scans or subscans.

🚀&nbsp;&nbsp; LLM-Powered Vulnerability Analysis: reNgine-ng provides detailed vulnerability descriptions, remediation strategies, and impact assessments using Large Language Models. Choose between **Ollama** (local, privacy-focused) or **OpenAI** for maximum flexibility. LLM-driven reports deliver comprehensive analysis with impact assessment and remediation strategies.

🥷&nbsp;&nbsp; LLM-Powered Attack Surface Generation: reNgine-ng uses LLM to suggest attacks you can likely perform on a subdomain based on reconnaissance data (page title, open ports, subdomain name, etc.) and provides the rationale. Optional GPU acceleration is available for faster analysis.

🖥️&nbsp;&nbsp; GPU Acceleration Support: Supercharge LLM analysis with optional GPU acceleration. Support for both NVIDIA and AMD GPUs means faster vulnerability analysis and the ability to use larger local models (e.g. Ollama) while maintaining data privacy.

🧭&nbsp;&nbsp;Continuous monitoring: Continuous monitoring is at the core of reNgine-ng's mission, and it's robust continuous monitoring feature ensures that their targets are under constant scrutiny. With the flexibility to schedule scans at regular intervals, penetration testers can effortlessly stay informed about their targets. What sets reNgine-ng apart is its seamless integration with popular notification channels such as Discord, Slack, and Telegram, delivering real-time alerts for newly discovered subdomains, vulnerabilities, or any changes in reconnaissance data.

## 🔧 Secator: modular architecture

Scans launch workflows; each workflow runs a set of tasks. Profiles control speed and stealth. Example: the **subdomain** scan runs four workflows in sequence, each with its own tasks.

```mermaid
flowchart TD
  Profile[Profiles]
  Scan["Scan: subdomain"]
  subgraph W1block [subdomain_recon]
    T1[subfinder, httpx, dnsx]
  end
  subgraph W2block [host_recon]
    T2[naabu, nmap, httpx]
  end
  subgraph W3block [url_crawl]
    T3[katana, gau, httpx]
  end
  subgraph W4block [url_vuln]
    T4[gf, dalfox, nuclei]
  end
  Scan --> W1block
  Scan --> W2block
  Scan --> W3block
  Scan --> W4block
  T1 --> Run[Run]
  T2 --> Run
  T3 --> Run
  T4 --> Run
  Profile --> Run
  Run --> Results[Results in reNgine-ng]
```

- **Scans** launch one or more **workflows** (e.g. subdomain scan runs subdomain_recon, host_recon, url_crawl, url_vuln).
- Each **workflow** runs modular **tasks** (subfinder, naabu, katana, nuclei, etc.).
- **Profiles** let you tune execution (speed and stealth).

## ⭐ Features

**reNgine-ng** delivers end-to-end reconnaissance with Secator at its core. Main capabilities:

### 🔧 Scan engine (Secator)

* **Scans**: Built-in scans (`subdomain`, `host`, `domain`, `url`, `network`) that chain workflows; choose by target type (domain, host, URL, CIDR).
* **Workflows**: Predefined workflows (e.g. `subdomain_recon`, `host_recon`, `url_crawl`, `url_vuln`, `domain_recon`, `wordpress`) and custom YAML workflows.
* **Tasks**: Modular tasks (from `secator/tasks/`) by category: recon (DNS, port, IP), URL (crawl, probe, fuzz), vulnerability (nuclei, wpscan, etc.), WAF, and more.
* **Profiles**: General (passive, active, full), speed (polite, paranoid, aggressive, insane), evasion (stealth, sneaky, tor), network (all_ports, http_headless, http_record).
* **Subscans**: Run a scan, workflow, or task set on selected subdomains without re-running the full pipeline.
* **Execution modes**: Workflow, Tasks, or Scan when starting a run; optional profiles per run.

### 🌐 Reconnaissance and data

* **Recon**: Subdomain discovery, IP and open ports, endpoint discovery, directory/file fuzzing, screenshots, vulnerability scanning (Nuclei, Dalfox, GF patterns, etc.), WHOIS, WAF detection, SSL/TLS checks; S3 and “interesting” subdomain/URL detection.
* **OSINT**: Meta and employee gathering, email discovery, passive sources.
* **Query and filters**: Natural-language style filters (e.g. `http_status>0&name=admin`), autosuggestions, recon data changes (new/removed subdomains and endpoints), duplicate endpoint removal, interesting subdomains.
* **Import/Export**: Targets via domain, IP, or CIDR; import/export subdomains and endpoints; interoperable with other tools.

### 🔖 Organization and collaboration

* **Projects**: Separate project spaces (e.g. bug bounty, client work) with their own dashboard and results; Secator scans/workflows shared across projects.
* **Roles**: Sys Admin, Penetration Tester, Auditor with defined permissions.
* **Organizations**: Tag targets into organizations for filtering and scan scope.

### 📊 Automation and reporting

* **Scheduling**: Quick Scan (immediate), Periodic scans (every X minutes/hours/days/weeks), Clocked scans (at a specific time).
* **Notifications**: Alerts on Slack, Discord, Telegram for new subdomains, vulnerabilities, or recon changes.
* **Reports**: PDF reports (full, vulnerability, recon); LLM-powered descriptions, impact, and remediation (Ollama or OpenAI); optional GPU acceleration for LLM; automatic reporting to HackerOne.
* **LLM**: Vulnerability analysis and Attack Surface Generator with rationale; optional NVIDIA/AMD GPU.

### ⚙️ Configuration and tooling

* **Proxy**: Proxy support for scans.
* **Wordlists and templates**: Custom wordlists; custom GF patterns and Nuclei templates (used by Secator workflows/tasks).
* **Toolbox**: Bundled utilities (whois, CMS detection, CVE lookup, etc.).
* **Insights**: Most common vulnerability/CVE, most vulnerable target/subdomain; related domains and TLDs; recon notes and todos.

### ✨ New in v3.0

* **Secator**: Scans, workflows, tasks, and profiles; subscans; cron-based scheduling (ScanSchedule).
* **Stack**: Python 3.13, Django 5.2, Ruff; PostgreSQL migration path 12→17.
* **API**: API key auth, pagination, advanced filters, BurpSuite integration.


## 🚀 Getting Started

* If this is your first time visiting reNgine-ng, here is a guide on [🚀 Getting Started ](Installation).
* If are already using reNgine-ng and wish to Update/Upgrade, head to [🔥 Update ](Installation#updating-rengine-ng).

## ⚡ Usage Guide

If have already installed reNgine-ng, and want to learn how to use, head to [⚡ Usage](Usage).

## 💻 Developer's Guide

If you wish to add new features or want to contribute to reNgine-ng, head to [Developer's Guide](Contributing)

## 🙋 Need Help

If [⚡ Usage](Usage) documentation is not sufficient, and you still need help, head to [💁 Discord](Community) section. This section contains instructions on how to join reNgine-ng discord server.

## 📹 Community published blogs/videos

Community may have published blogs/videos on your own language. Please check the [community published blogs/videos here](Presentations).

## 🛡️ Reporting Security Issues

If you have found any security issues on reNgine-ng, we recommend reporting them immediately on Discord by joining an admin.

> [!CAUTION]
> Please do not disclose any security vulnerabilities on Github issues.

Guide on [How to report security issues](Security) is available.

## 🤖 Changelogs

If you want to know the latest changes in reNgine-ng, head to [🤖 Changelog](Changelog).

## 📄 License

reNgine-ng is licensed under the GNU General Public License v3.0
