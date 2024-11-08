# reNgine-ng installation for Hackers

This section aims to answer some of the most frequently asked questions on installing reNgine-ng.

> [!CAUTION]
> It is recommended that you follow each steps to avoid encountering any errors/issues during the setup.

## 📋 Prerequisites

Running reNgine-ng on local machine is a very straight forward process. 

You'll need `docker`, `docker compose` and `make` to build and run reNgine-ng on local machine.

### Docker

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

### Docker Compose

> [!CAUTION]
> Minimal version of `docker compose` to use reNgine-ng is 2.2.0.

> [!TIP]
> You can check your current version of `docker compose` by running `docker compose version`

If you're running **Docker Desktop** you can skip installing `docker-compose` as `docker compose` comes along with Docker Desktop. This applies for both Windows and MacOS users.

If you're using Linux distributions or WSL (without Docker Desktop), you will still need to install the latest `docker compose` and the [installation steps](https://docs.docker.com/compose/install/linux/) are similar.

### Make

You can install `make` by:
- using the package manager of your Linux distribution (apt, dnf, yum, pacman, etc.)
- following the steps from: https://www.gnu.org/software/make/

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
> **It's recommended to install reNgine on a Debian-based OS like Ubuntu or any other Debian-based distribution.**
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

# 🔄 Updating reNgine-ng


> [!TIP]
> You can always update reNgine-ng to the latest release unless otherwise [stated in the changelog](Changelog).
>
> [Please ensure backwards compatibility before updating reNgine-ng.](Changelog#backwards-compatibility-check)

> [!WARNING]
> Like major release 2.0, reNgine-ng is not backwards compatible. This is due to many changes added in reNgine-ng and to skip worrying about django migrations and other configuration issues, sometimes (some major releases) may not be backwards compatible.
> 
> In this case, please do not update/upgrade reNgine-ng. Please do a fresh installation.

## reNgine-ng Upgrade from 2.0.x to 2.1.0

> [!WARNING]
> **Release 2.1.0 has evolved to a Docker rootless architecture**
>
> Please ensure to set correct permissions for the volumes according to the steps below.

1. make a backup of your .env file
2. `git checkout release/2.1.0`
3. `git pull origin release/2.1.0`
4. copy `.env-dist` to `.env` and modify certificate/postgres credentials (do not copy/paste .env)
5. `sudo ./install.sh`
6. After upgrade, which should fail to start the Celery container, do a `make down`, change volumes permissions
```sh
sudo docker run --rm -v rengine_tool_config:/data alpine sh -c "chown -R 1000:1000 /data"
sudo docker run --rm -v rengine_nuclei_templates:/data alpine sh -c "chown -R 1000:1000 /data"
sudo docker run --rm -v rengine_scan_results:/data alpine sh -c "chown -R 1000:1000 /data"
sudo docker run --rm -v rengine_wordlist:/data alpine sh -c "chown -R 1000:1000 /data"
```
7. Check permissions inside volume, it should be 1000:1000
```sh
sudo docker run --rm -v rengine_tool_config:/data alpine sh -c "ls -lh /data"
sudo docker run --rm -v rengine_nuclei_templates:/data alpine sh -c "ls -lh /data"
sudo docker run --rm -v rengine_scan_results:/data alpine sh -c "ls -lh /data"
sudo docker run --rm -v rengine_wordlist:/data alpine sh -c "ls -lh /data"
```
8. `make up`

## ⚡ Quick Update

Updating is as simple as running the following command:

1. Go to your reNgine-ng root directory and run the update script.

    ```bash
    cd scripts
    sudo ./update.sh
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

# 🗑️ Uninstalling reNgine-ng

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

2. You will be prompted to confirm the uninstallation

    ![](static/uninstall/uninstall.png)

3. Uninstallation process starts, if successful you will see the following screen

    ![](static/uninstall/uninstalling.png)

    - Containers will be stopped
    - Images will be removed
    - Volumes will be removed
    - Networks will be removed
    - All data will be lost

4. Uninstallation process will finish, if successful you will be prompted to delete reNgine-ng Docker images

    ![](static/uninstall/uninstalled.png)

    > [!NOTE]
    > This step ask you if you want to remove docker images.
    > 
    > Removing images will free up some space, but if you want to install reNgine-ng again, you will have to download or build the images again.

5. If successfull you will see 

    ![](static/uninstall/images-remove.png)

6. Then you will be prompted to remove all Docker-related leftovers

    ![](static/uninstall/leftovers.png)

    > [!CAUTION]
    > Be very careful with this step, because it will delete all docker-related leftovers.
    > 
    > If it's not a VM dedicated to reNgine-ng, you will lose **ALL YOUR DOCKER DATAS**

7. Uninstallation process will finish, if successful you will see the following screen

    ![](static/uninstall/uninstall-finished.png)

Thank you for using reNgine-ng.
