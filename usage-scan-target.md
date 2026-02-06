# 🎯 Scanning the Targets

Once you have added the targets, you can perform the scan on the targets. Scan can be of two types:

- [Quick Scan](#quick-scan) aka Immediate Scan

- [Schedule Scan](#schedule-scan)
    - [Periodic Scan](#periodic-scan)
    - [Clocked Scan ](#clocked-scan)

Initiating the scan in reNgine-ng is a simple and straightforward process. If you have already defined the [Targets](usage-targets) and a Secator runner (scan, workflow, or tasks), see [Secator](usage-secator) and [Secator Subscan](usage-secator-subscan).

### ⚡ Quick Scan

Quick Scan performs an immediate scan on the targets. From the targets section, click the Quick Scan icon (lightning symbol).

You will be asked to choose a Secator runner (workflow, scan, or tasks) and optionally a profile.

![](static/usage/secator_choose_runner_and_profiles.png)

Choose your preferred runner and profile, then click Next.

#### 📥 Importing Subdomains

If you have your own recon methodology for gathering subdomains, you can now import them directly into reNgine-ng.

You can paste subdomains into the **Import Subdomains** text area.

#### 🚫 Out of Scope Subdomains

If you wish to skip any subdomains, you can insert those subdomains here . reNgine-ng will not perform any scans on those subdomains.

You can paste subdomains into the **Out of Subdomains** text area.

![](static/usage/quick_scan_secator_import_subdomains.png)


### 📅 Schedule Scan

With the recent upgrade, you can schedule the scan in the future. The two types of scheduled scans are:

![](static/usage/secator_schedule.png)

#### 🔄 Periodic Scan

reNgine-ng provides the ability to periodically schedule the scan like, "I want to scan example.com every 10 minutes" or "I want to schedule the scan every 10 days".


> [!TIP]
> "Periodic scan will allow you to schedule the scan every X"
> * Minutes
> * Hours
> * Days
> * Weeks
> * Months

![](static/usage/secator_schedule_periodic.png)

#### 🕐 Clocked Scan

Clocked scan are different than Periodic Scan. In clocked scan, you can schedule the scan at a specific time. Like, "I want to schedule the scan at 3 pm 26th August 2021."

> [!WARNING]
> **Clocked Scan are one time task.**

![](static/usage/secator_schedule_clocked.png)

### 📊 Scan Status

reNgine-ng has 5 different scan status.

> [!TIP]
>  "Scan Status"
> * **Successful**: The target is successfully scanned.
> * **Scanning**: The target is being currently scanned.
> * **Pending**: The target is currently on pending mode. reNgine-ng can scans targets in parallel, suppose when there are more than 4 targets being scanned at a time, the 5th target goes into pending mode. Once the scan is completed, the 5th scan automatically goes into **Scanning** mode.
> * **Aborted**: The scan has been force stopped by the user.
> * **Failed**: The scan has been failed.
