# 📦 reNgine-ng installation for pentesters

This section aims to answer some of the most frequently asked questions on installing reNgine-ng.

> [!CAUTION]
> It is recommended that you follow each steps to avoid encountering any errors/issues during the setup.

## 📋 Prerequisites

Running reNgine-ng on local machine is a very straight forward process.

You'll need `docker`, `docker compose` and `make` to build and run reNgine-ng on local machine.

> [!TIP]  
> **New in v2.2.0**: GPU acceleration support for LLM analysis! Check the [LLM & GPU Support guide](usage-llm-gpu) for enhanced AI-powered vulnerability analysis.

### 🐳 Docker

> [!CAUTION]
> Minimal version of Docker to use reNgine-ng is 20.10.0.

> [!TIP]
> You can check your current version of Docker by running `docker version`

#### Docker installation on Linux/Windows/MacOS

Docker provides very good documentation on how to install Docker based on your Operating System.

You have two ways to install Docker:

- Installing Docker Desktop is as easy as double clicking the `InstallDocker.msi` installer. You can find the installation guide [here.](https://docs.docker.com/desktop/)
- Install Docker Engine (recommended for server/production) from [the documentation here.](https://docs.docker.com/engine/install/)

#### Docker installation on Windows WSL

> [!CAUTION]
> Not recommended

Nick Janetakis has a well written blog and a Video guide on [how to install Docker on Windows Subsystem Linux](https://nickjanetakis.com/blog/a-linux-dev-environment-on-windows-with-wsl-2-docker-desktop-and-more). Please follow the video/blog guide on how to install Docker on WSL.

### 🐳 Docker Compose

> [!CAUTION]
> Minimal version of `docker compose` to use reNgine-ng is 2.2.0.

> [!TIP]
> You can check your current version of `docker compose` by running `docker compose version`

If you're running **Docker Desktop** you can skip installing `docker-compose` as `docker compose` comes along with Docker Desktop. This applies for both Windows and MacOS users.

If you're using Linux distributions or WSL (without Docker Desktop), you will still need to install the latest `docker compose` and the [installation steps](https://docs.docker.com/compose/install/linux/) are similar.

### 🔨 Make

You can install `make` by:

- using the package manager of your Linux distribution (apt, dnf, yum, pacman, etc.)
- following the steps from: <https://www.gnu.org/software/make/>

## ⚡ Quick Installation

If you are on Ubuntu/RHEL/Linux, install script is provided for quick installation.

Follow [⚡ Quick Installation instructions](install-quick).

## 📋 Standard Installation

This guide is divided into several sections based on the frequently asked questions:

- [Running reNgine-ng on local machine](#%EF%B8%8F-running-rengine-ng-on-local-machine)
- [Running reNgine-ng on VPS](#-running-rengine-ng-on-vps)
- [Running reNgine-ng with your own managed database](#-running-rengine-ng-with-your-own-managed-database)

## 🖥️ Running reNgine-ng on local machine

> [!IMPORTANT]
> **It's recommended to install reNgine-ng on a Debian-based OS like Ubuntu or any other Debian-based distribution.**
> reNgine-ng is heavily tested on this distribution.
> If you don't have a Debian-based OS, you can install a Debian-based OS on a virtual machine like VirtualBox or VMWare to run reNgine-ng on your local machine.

[Quick Install reNgine-ng on Ubuntu or Kali](install-quick)

[Installing reNgine-ng on Windows or Mac](install-detailed)

## 🌎 Running reNgine-ng on VPS

While the installation step should be very similar across all VPS providers, an example of running reNgine-ng on DigitalOcean is provided.

[How to Install reNgine-ng on DigitalOcean or any VPS](install-vps)

## 💾 Running reNgine-ng with your own managed database

It is a good idea to run reNgine-ng using managed database, or remote database.

Find [how to use reNgine-ng with managed/remote database](install-remotedb)

## 🏊 PgBouncer connection pooler (enabled by default)

PgBouncer pools database connections so that the web app and background threads do not exhaust PostgreSQL connections under load. It is enabled by default in the stack; you can tune it or disable it via `.env`.

[PgBouncer – benefits, configuration and documentation links](install-pgbouncer)

## Redis – Production host configuration

Redis is used for WebSockets (Channels), Celery broker/result backend, and optional cache. On production hosts, enable memory overcommit (sysctl) so Redis does not crash or restart under load.

[Redis – sysctl and production stability](install-redis)

## 🔧 Deploying Secator workers on remote hosts

To run scans on remote machines (VPS, internal network), you can deploy Secator workers that connect to your reNgine-ng Redis and API.

[Deploying Secator workers (install-worker)](install-worker)

## 🔄 Updating reNgine-ng

> [!TIP]
> You can always update reNgine-ng to the latest release, using our [`update.sh`](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/scripts/update.sh) script, unless otherwise [stated in the changelog](Changelog). Do check the [breaking changes](Installation#breaking-changes).
>
> [Please ensure backwards compatibility before updating reNgine-ng.](install-backward-compatibility)

> [!WARNING]
> **DOMAIN_NAME and CSRF:** Set **DOMAIN_NAME** in `.env` to the hostname or domain you use to access reNgine-ng (e.g. your server hostname or IP). If it does not match the URL you use in the browser, you may get "CSRF verification failed" errors. After updating, verify or adjust `DOMAIN_NAME` before using the web interface.

> [!WARNING]
> Just like the major release 2.0, reNgine-ng is not backwards compatible. This is due to many changes added in reNgine-ng and to skip worrying about django migrations and other configuration issues, sometimes (some major releases) may not be backwards compatible.
>
> In this case, please do not update/upgrade reNgine-ng. Please perform a fresh installation.

### ⚠️ Breaking changes

> [!IMPORTANT]
As outlined above, sometimes reNgine-ng can not be backwards compatible due to significant changes. Read below which versions are affected and what the breaking changes per version are.

<details>

<summary>Upgrade from 2.0.x to 2.1.x</summary>

**Release 2.1.0 has evolved to a Docker rootless architecture. Please ensure to set correct permissions for the volumes according to the steps below.**

### 📋 Prerequisites

You must use a normal account with sudo access to install reNgine-ng. If you are using root, you will be facing permission issues and reNgine-ng will not work.

1. Create a new user with sudo access:

```sh
sudo adduser rengine
sudo usermod -aG sudo rengine
```

1. Logout and login as the new user

1. From the root of your reNgine-ng directory:

    1. Make a backup of your `.env` file outside the directory
    2. Stop & remove containers with `make down`
    3. Get latest release with `git checkout master && git pull`
    4. Copy `.env-dist` to `.env` and modify credentials and other settings according to your old .env file<br>
    **DO NOT COPY YOUR OLD .ENV FILE**
    5. `sudo ./install.sh`
    6. reNgine-ng should be started successfully

    After upgrade, if you encounter permission issues, check the wiki section [Support](Support), it will help you fix the issues. If not, come and discuss with us on [Discord](Community).

</details>

<details>

<summary>Upgrade from 2.1.0 to >= 2.1.1</summary>

Updating is as simple as running the following command:

1. Go to your reNgine-ng root directory and run the update script.

    ```bash
    sudo scripts/update.sh
    ```

2. If your version is up to date you will see the following screen and update will finished

    ![](static/update/uptodate.png)

3. If not up to date you will see the following screen

    ![](static/update/update.png)

4. After you accept, you will be prompted to choose the type of update : **prebuilt images** or **build from source**

    ![](static/update/install-type.png)

5. Then, lastly, you will be prompted to re-apply your local changes after update.

    ![](static/update/apply-local-changes.png)

6. Update process starts, if successful you will see the following screen

    ![](static/update/updating.png)

</details>

<details>

<summary>Upgrade from 2.x to 3.0 (Secator)</summary>

Version 3.0 switches to a **Secator-first** architecture. Major changes:

- **Scan engine**: All new scans use **Secator** (workflows, tasks, scans). The legacy YAML scan engine and "Tools Arsenal" (adding external tools) are **removed**; see [Usage Secator](usage-secator) and [Legacy Scan Engine (archived)](usage-scan-engine).
- **Celery**: Celery Beat is no longer used for scheduling; scheduled scans are run by a **loop inside the web container** (no separate cron daemon). See [Scanning targets – How scheduling works](usage-scan-target#%EF%B8%8F-how-scheduling-works-for-operators).
- **Workers**: Secator workers use **SSH** (no shared Redis). Deploy and manage them from **Scan Engine** → **Workers**; see [Secator Workers](usage-worker) and [install-worker](install-worker).

**Before upgrading:** Back up your database (e.g. `make db-backup`). Review [Usage Secator](usage-secator) and [Scan parameters](usage-scan-params). After upgrade, create or select Secator workflows/scans when starting a scan; legacy scan configurations remain visible for historical data only.

### Upgrade procedure (2.x → 3.0)

1. **Back up the database** (from the reNgine-ng repo root):

   ```bash
   make db-backup
   ```

2. **Run the update script** as root from the repository root:

   ```bash
   sudo ./scripts/update.sh
   ```

   The script will:
   - Compare the current version with the latest release (or the remote branch if you are not on `master`).
   - Ask whether to proceed, then prompt for **install type** (pre-built images or build from source) and whether to **re-apply local changes** after the update.
   - Stop services (`make down`), stash local changes, run `git pull`, then re-run itself in post-update mode.
   - In post-update mode: start or build services (`make up` or `make build_up`), **merge `.env` with `.env-dist`** (add any missing keys; `POSTGRES_HOST` and `POSTGRES_PORT` are taken from `.env-dist` so PgBouncer is used when configured), wait for the web container, **ensure the Secator API key** is set in `.env` (generates one if missing or still the placeholder), load Secator components, and optionally re-apply your stashed changes.

3. **Non-interactive upgrade** (e.g. from cron or CI):

   ```bash
   sudo ./scripts/update.sh -n
   ```

   Use environment variables to control behaviour: `RENGINE_UPDATE_INSTALL_TYPE=source` or `pre-built`, `RENGINE_UPDATE_APPLY_CHANGES=y` or `n`. To force an update when the version is not older than the latest release (e.g. when testing a branch), add `--force`.

4. **If the update fails** during post-update steps (e.g. after `git pull`), you can retry only the post-update phase without pulling again:

   ```bash
   sudo ./scripts/update.sh --resume
   ```

5. **Log file:** The run writes a single log to `logs/rengine_update_YYYY-MM-DD_HHMMSS.log`. If you report an issue, attach this file.

After a successful upgrade, the **Secator API key** is stored in `.env` under `SECATOR_ADDONS_API_KEY`. It is used by the web app and by Secator workers; do not remove or change it unless you regenerate it manually (e.g. `make shell` then `python3 manage.py generate_secator_api_key --recreate --show-key`).

</details>

## 🗑️ Uninstalling reNgine-ng

Uninstall script for reNgine-ng is provided with project.

> [!CAUTION]
> Uninstall script could delete all the docker containers, images, volumes, networks, etc.
>
> **Make sure to backup your data before completeley uninstalling reNgine-ng.**
>
> Removing containers and images will not be a problem, but **removing volumes will cause all data to be lost**.

1. Go to your reNgine-ng root directory and run the uninstall script.

    ```bash
    cd scripts
    sudo ./uninstall.sh
    ```

1. You will be prompted to confirm the uninstallation

    ![](static/uninstall/uninstall.png)

1. Uninstallation process starts, if successful you will see the following screen

    ![](static/uninstall/uninstalling.png)

    - Containers will be stopped
    - Images will be removed
    - Volumes will be removed
    - Networks will be removed
    - All data will be lost

1. Uninstallation process will finish, if successful you will be prompted to delete reNgine-ng Docker images

    ![](static/uninstall/uninstalled.png)

> [!NOTE]
> This step ask you if you want to remove docker images.
>
> Removing images will free up some space, but if you want to install reNgine-ng again, you will have to download or build the images again.

1. If successful you will see

    ![](static/uninstall/images-remove.png)

1. Then you will be prompted to remove all Docker-related leftovers

    ![](static/uninstall/leftovers.png)

> [!CAUTION]
> Be very careful with this step, because it will delete all docker-related leftovers.
>
> If it's not a VM dedicated to reNgine-ng, you will lose **ALL YOUR DOCKER DATA**

1. Uninstallation process will finish, if successful you will see the following screen

    ![](static/uninstall/uninstall-finished.png)

Thank you for using reNgine-ng.
