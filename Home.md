# reNgine-ng

![](static/banner-rengine-ng.png)

## 🥷 About reNgine-ng

reNgine-ng is not an ordinary reconnaissance suite; it's a game-changer! We've turbocharged the traditional workflow with groundbreaking features that is sure to ease your reconnaissance game. reNgine-ng redefines the art of reconnaissance with highly configurable scan engines, recon data correlation, continuous monitoring, LLM-powered Vulnerability Analysis (with GPU acceleration), advanced multi-phase workflow orchestration, Project Management and role based access control etc.

🦾&nbsp;&nbsp; reNgine-ng has advanced reconnaissance capabilities, harnessing a range of open-source tools to deliver a comprehensive web application reconnaissance experience. With it's intuitive User Interface, it excels in subdomain discovery, pinpointing IP addresses and open ports, collecting endpoints, conducting directory and file fuzzing, capturing screenshots, and performing vulnerability scans. To summarize, it does end-to-end reconnaissance. With WHOIS identification and WAF detection, it offers deep insights into target domains. Additionally, reNgine-ng also identifies misconfigured S3 buckets and find interesting subdomains and URLS, based on specific keywords to helps you identify your next target, making it an go to tool for efficient reconnaissance.

🗃️&nbsp; &nbsp; Say goodbye to recon data chaos! reNgine-ng seamlessly integrates with a database, providing you with unmatched data correlation and organization. Forgot the hassle of grepping through json, txt or csv files. Plus, our custom query language lets you filter reconnaissance data effortlessly using natural language like operators such as filtering all alive subdomains with `http_status>0` and also filter all subdomains that are alive and has admin in name `http_status>0&name=admin`

🔧&nbsp;&nbsp; reNgine-ng offers unparalleled flexibility through its highly configurable scan engines, based on a YAML-based configuration. It offers the freedom to create and customize recon scan engines based on any kind of requirement, users can tailor them to their specific objectives and preferences, from thread management to timeout settings and rate-limit configurations, everything is customizable. Additionally, reNgine-ng offers a range of pre-configured scan engines right out of the box, including Full Scan, Passive Scan, Screenshot Gathering, and the OSINT Scan Engine. These ready-to-use engines eliminate the need for extensive manual setup, aligning perfectly with reNgine-ng's core mission of simplifying the reconnaissance process and enabling users to effortlessly access the right reconnaissance data with minimal effort.

💎&nbsp;&nbsp;Subscans: Subscan is a game-changing feature in reNgine-ng, setting it apart as the only open-source tool of its kind to offer this capability. With Subscan, waiting for the entire pipeline to complete is a thing of the past. Now, users can swiftly respond to newfound discoveries during reconnaissance. Whether you've stumbled upon an intriguing subdomain and wish to conduct a focused port scan or want to delve deeper with a vulnerability assessment, reNgine-ng has you covered.

📃&nbsp;&nbsp; PDF Reports: In addition to its robust reconnaissance capabilities, reNgine-ng goes the extra mile by simplifying the report generation process, recognizing the crucial role that PDF reports play in the realm of end-to-end reconnaissance. Users can effortlessly generate and customize PDF reports to suit their exact needs. Whether it's a Full Scan Report, Vulnerability Report, or a concise reconnaissance report, reNgine-ng provides the flexibility to choose the report type that best communicates your findings. Moreover, the level of customization is unparalleled, allowing users to select report colors, fine-tune executive summaries, and even add personalized touches like company names and footers. With LLM integration (supporting both local Ollama models and OpenAI), your reports aren't just a report, with remediation steps, and impacts, you get 360-degree view of the vulnerabilities you've uncovered.

🔖&nbsp; &nbsp; Say Hello to Projects! reNgine-ng 2.0 introduces a powerful addition that enables you to efficiently organize your web application reconnaissance efforts. With this feature, you can create distinct project spaces, each tailored to a specific purpose, such as personal bug bounty hunting, client engagements, or any other specialized recon task. Each projects will have separate dashboard and all the scan results will be separated from each projects, while scan engines and configuration will be shared across all the projects.

⚙️&nbsp; &nbsp; Roles and Permissions! Begining reNgine-ng 2.0, we've taken your web application reconnaissance to a whole new level of control and security. Now, you can assign distinct roles to your team members—Sys Admin, Penetration Tester, and Auditor—each with precisely defined permissions to tailor their access and actions within the reNgine-ng ecosystem.

* 🔐 Sys Admin: Sys Admin is a super user that has permission to modify system and scan related configurations, scan engines, create new users, add new tools etc. Super user can initiate scans and subscans effortlessly.

* 🔍 Penetration Tester: Penetration Tester will be allowed to modify and initiate scans and subscans, add or update targets, etc. A penetration tester will not be allowed to modify system configurations.
* 📊 Auditor: Auditor can only view and download the report. An auditor can not change any system or scan related configurations nor can initiate any scans or subscans.

🚀&nbsp;&nbsp; LLM-Powered Vulnerability Analysis: Get ready for the future of penetration testing reports with reNgine-ng's groundbreaking feature: "LLM-Powered Report Generation"! With the power of Large Language Models (both local Ollama models and OpenAI's GPT), reNgine-ng now provides you with detailed vulnerability descriptions, remediation strategies, and impact assessments that read like they were written by a human security expert! **But that's not all!** Our LLM-driven reports go the extra mile by providing comprehensive analysis with detailed impact assessment and remediation strategies. With reNgine-ng 2.2.0, choose between privacy-focused local models or cloud-based OpenAI for maximum flexibility.

🥷&nbsp;&nbsp; LLM-Powered Attack Surface Generation: With reNgine-ng 2.2.0, reNgine-ng seamlessly integrates with LLM to identify the attacks that you can likely perform on a subdomain. By making use of reconnaissance data such as page title, open ports, subdomain name etc, reNgine-ng can advice you the attacks you could perform on a target. reNgine-ng will also provide you the rationale on why the specific attack is likely to be successful. Now with GPU acceleration support for lightning-fast analysis!

🖥️&nbsp;&nbsp; GPU Acceleration Support: New in reNgine-ng 2.2.0! Supercharge your LLM analysis with optional GPU acceleration. Support for both NVIDIA and AMD GPUs means faster vulnerability analysis, reduced processing time, and the ability to use larger, more sophisticated local models for enhanced accuracy while maintaining complete data privacy.

🧭&nbsp;&nbsp;Continuous monitoring: Continuous monitoring is at the core of reNgine-ng's mission, and it's robust continuous monitoring feature ensures that their targets are under constant scrutiny. With the flexibility to schedule scans at regular intervals, penetration testers can effortlessly stay informed about their targets. What sets reNgine-ng apart is its seamless integration with popular notification channels such as Discord, Slack, and Telegram, delivering real-time alerts for newly discovered subdomains, vulnerabilities, or any changes in reconnaissance data.

## 🔄 reNgine-ng Scan Workflow

reNgine-ng employs a sophisticated multi-phase workflow that ensures comprehensive and efficient reconnaissance. The workflow is designed to maximize data correlation and minimize redundant operations through intelligent task orchestration.

```mermaid
graph TD
    A["🎯 Scan Initiation"] --> B["📋 Task Configuration"]
    B --> C["🏗️ Workflow Builder"]
    
    C --> D["📍 Phase 1: Initial Discovery"]
    D --> E["🌐 Subdomain Discovery"]
    D --> F["🔍 OSINT Gathering"]
    
    E --> G["🔄 Pre-Crawl"]
    F --> G
    G --> H["📊 HTTP Service Detection<br/>Port Analysis"]
    
    H --> I["📍 Phase 2: Reconnaissance"]
    I --> J{"🔓 Port Scan<br/>Enabled?"}
    I --> K{"🔗 Fetch URLs<br/>Enabled?"}
    
    J -->|Yes| L["🔓 Port Scanning<br/>Service Enumeration"]
    K -->|Yes| M["🔗 URL Discovery<br/>Endpoint Gathering"]
    
    L --> N["🔄 Intermediate Crawl"]
    M --> N
    N --> O["📊 Service Correlation"]
    
    O --> P["📍 Phase 3: Final Tasks"]
    P --> Q["📁 Directory Fuzzing"]
    P --> R["🛡️ Vulnerability Scanning"]
    P --> S["📸 Screenshot Capture"]
    P --> T["🔍 WAF Detection"]
    
    Q --> U["🔄 Post-Crawl Verification"]
    R --> U
    S --> U
    T --> U
    
    U --> V["📈 Report Generation"]
    V --> W["🤖 LLM Analysis<br/>(if enabled)"]
    W --> X["✅ Scan Complete"]
    
    style A fill:#e1f5fe,color:#000000
    style D fill:#f3e5f5,color:#000000,stroke:#9c27b0,stroke-width:2px
    style I fill:#fff3e0,color:#000000,stroke:#ff9800,stroke-width:2px
    style P fill:#e8f5e8,color:#000000,stroke:#4caf50,stroke-width:2px
    style V fill:#fce4ec,color:#000000,stroke:#e91e63,stroke-width:2px
    style X fill:#e0f2f1,color:#000000
```

**Key Workflow Features:**

- **🔄 Parallel Processing**: Initial discovery tasks run simultaneously for speed
- **📊 Data Correlation**: Each phase builds upon previous discoveries
- **🎯 Smart Crawling**: Multiple crawl phases ensure comprehensive coverage
- **⚡ Conditional Execution**: Tasks execute based on engine configuration
- **🔗 Chain Orchestration**: Celery workflow ensures proper task sequencing
- **🛡️ Error Handling**: Robust error handling with automatic fallbacks

## ⭐ Features

**reNgine-ng** is packed with features that no any open other source tool provides. Here are some list of cool features supported by reNgine-ng:

### Features

* Reconnaissance:
  * Subdomain Discovery
  * IP and Open Ports Identification
  * Endpoints Discovery
  * Directory/Files fuzzing
  * Screenshot Gathering
  * Vulnerability Scan
    * Nuclei
    * Dalfox XSS Scanner
    * CRLFuzzer
    * Misconfigured S3 Scanner
  * WHOIS Identification
  * WAF Detection
* OSINT Capabilities
  * Meta info Gathering
  * Employees Gathering
  * Email Address gathering
  * Google Dorking for sensitive info and urls
* Projects, create distinct project spaces, each tailored to a specific purpose, such as personal bug bounty hunting, client engagements, or any other specialized recon task.
* Perform Advanced Query lookup using natural language alike and, or, not operations
* Highly configurable YAML-based Scan Engines
* Support for Parallel Scans
* Support for Subscans
* Recon Data visualization
* LLM Vulnerability Description, Impact and Remediation generation (OpenAI + Local Ollama models)
* LLM Attack Surface Generator with GPU acceleration support
* Multiple Roles and Permissions to cater a team's need
* Customizable Alerts/Notifications on Slack, Discord, and Telegram
* Automatically report Vulnerabilities to HackerOne
* Recon Notes and Todos
* Clocked Scans (Run reconnaissance exactly at X Hours and Y minutes) and Periodic Scans (Runs reconnaissance every X minutes/- hours/days/week)
* Proxy Support
* Screenshot Gallery with Filters
* Powerful recon data filtering with autosuggestions
* Recon Data changes, find new/removed subdomains/endpoints
* Tag targets into the Organization
* Smart Duplicate endpoint removal based on page title and content length to cleanup the reconnaissance data
* Identify Interesting Subdomains
* Custom GF patterns and custom Nuclei Templates
* Edit tool-related configuration files (Nuclei, Subfinder, Naabu, amass)
* Add external tools from Github/Go
* Interoperable with other tools, Import/Export Subdomains/Endpoints
* Import Targets via IP and/or CIDRs
* Report Generation
* Toolbox: Comes bundled with most commonly used tools during penetration testing such as whois lookup, CMS detector, CVE lookup, etc.
* Identification of related domains and related TLDs for targets
* Find actionable insights such as Most Common Vulnerability, Most Common CVE ID, Most Vulnerable Target/Subdomain, etc.

### 🆕 New in v2.2.0

* **🖥️ GPU Acceleration**: NVIDIA and AMD GPU support for LLM operations
* **🤖 Enhanced LLM Integration**: Support for local Ollama models alongside OpenAI
* **🔄 Advanced Workflow Engine**: Multi-phase scan orchestration with intelligent task sequencing
* **🌐 Enhanced HTTP Crawling**: Advanced port detection with common, uncommon, and comprehensive port scanning options
* **⚡ Improved Performance**: Optimized Celery task management and queue distribution
* **🔧 Enhanced Tool Integration**: Updated security tools (Nuclei v3.4.7, HTTPx v1.7.1, Subfinder v2.8.0, etc.)
* **📊 Real-time Progress Tracking**: WebSocket-based model download progress and scan monitoring
* **🎯 Flexible Scan Strategies**: Pre-configured engines for different reconnaissance scenarios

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

## License

reNgine-ng is licensed under the GNU General Public License v3.0
