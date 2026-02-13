# 🎯 Secator Subscan

reNgine-ng 3.0+ uses **Secator** for subscans: run a **scan**, **workflow**, or **tasks** on selected subdomains. Results are saved automatically in reNgine-ng.

## ❓ What is a Secator subscan?

You choose one or more subdomains, then run a **Secator scan** (full chain of workflows), a **workflow**, or **individual tasks** (e.g. port scan, URL crawl, nuclei). Scans and workflows launch their tasks in order; you only pick the runner and optional profiles.

## 🖥️ Using the interface

1. Go to **Targets** → **Subdomains**, select the subdomains you want, then click **Initiate Further Scan**.
2. In the modal, choose **Secator mode** (recommended):
   - **Scan**: a full chain of workflows (e.g. subdomain, host, url) — same as for main scans; runs several workflows in sequence on the selected subdomains.
   - **Workflow**: a single workflow (e.g. Subdomain Reconnaissance, Host Reconnaissance, URL Crawling, URL Vulnerability Scan, WordPress Scan).
   - **Tasks**: individual tools (e.g. subfinder, naabu, httpx, nuclei, ffuf, aquatone, wafw00f, gobuster).
3. Optionally set **speed** and **stealth** profiles. In **Advanced config** you can choose **Run on worker** (Local or a specific Secator worker) for this subscan.
4. Start the subscan.

*Screenshot: Targets → Subdomains with selection and Initiate Further Scan.*

![](static/usage/secator_subscan_subdomains_initiate.png)

*Screenshot: Subscan modal — Secator mode, scan/workflow/tasks choice, profiles.*

![](static/usage/secator_subscan_modal.png)

**Legacy mode** (deprecated) remains for backward compatibility only; use Secator for new subscans.

### 📋 Scans, workflows and tasks

The same **scans**, **workflows** and **tasks** as for main scans are available for subscans. See [Secator — Built-in workflows and scans](usage-secator#built-in-workflows-and-scans) for the full list (scans, workflows, and tasks by category from `secator/tasks/`).

## ⚙️ Performance profiles

Subscans use the same Secator profiles as main scans (general, speed, evasion, network). When starting a subscan you can select the profiles that fit your target (e.g. `polite`, `aggressive`, `stealth`, `tor`).

See [Secator — Performance profiles](usage-secator#performance-profiles) for the full list and use cases.

## 🔌 API

Subscans can be started via `POST /api/action/initiate/subtask/` with JSON body: `subdomain_ids`, and either a **scan** (e.g. scan type/name), `workflow_id` / `workflow_name`, or `task_names`, plus optional `speed_profile` and `stealth_profile`. Legacy parameters `engine_id` and `tasks` are still accepted for backward compatibility.

## 🔄 Legacy task mapping

For legacy task to Secator task mapping (e.g. `subdomain_discovery` → `subfinder`, `port_scan` → `naabu`), see [Migration from legacy scan engines](usage-secator#migration-from-legacy-scan-engines) in the Secator guide.

## 📊 Monitoring and results

**Scan History** and **Scan Activity** show subscan status. Results are written automatically: new subdomains, endpoints, vulnerabilities, ports, technologies.

If a subscan does not start, check that subdomains exist and review **Scan Engine** → **Logs**. For slow runs, try a faster speed profile or fewer tasks.

## 📚 Resources

- [Secator](usage-secator)
- [Scanning targets](usage-scan-target)

---

*Secator subscans in reNgine-ng 3.0+. For earlier versions, see the legacy documentation.*
