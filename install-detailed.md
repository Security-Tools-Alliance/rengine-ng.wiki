# Installing reNgine-ng on Linux/Windows/Mac

This document aims to provide detailed instructions on setting up and running the **reNgine-ng**.

> [!TIP]
> If you wish to run reNgine-ng on any Debian Linux (like Ubuntu), there is an installation script that will ease your Docker installation and performs the required setup for you. Consider using it, see [Quick Installation](#quick-installation). You can skip prerequisites **if you are running Ubuntu**.

This document is further divided into 2 parts:

1. [Prerequisites](#prerequisites)

2. [reNgine-ng Installation](#rengine-installation)

## Prerequisites

**reNgine-ng** uses several scripts and tools. Those tools or scripts rely on various tools to be installed like Go, Python, etc, and to avoid any dependency issues, we decided to use Docker. Using Docker will not only ease the dependency issues but will also ease the installation steps. As a penetration tester, you don't want to focus on solving dependency issues and installing required tools, etc. With few installation steps, you should be good to run **reNgine-ng**.

**reNgine-ng** requires `docker`, `docker compose` and `make` to be installed before you begin installing rengine. However, if you do not have those packages installed, `install.sh` will attempt to install them.

### Docker

Docker provides very good documentation on how to install Docker based on your Operating System. You can [follow the documentation here.](https://docs.docker.com/get-docker/)

#### Docker installation on Ubuntu/Linux Distributions

Install Docker using the [official documentation](https://docs.docker.com/engine/install/)

#### Docker installation on Windows

Docker requires [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) to be installed on your Windows OS. Installing Docker Desktop is as easy as double clicking the `InstallDocker.msi` installer.

#### Docker installation on Mac OS

Docker requires [Docker Desktop](https://docs.docker.com/desktop/install/mac-install/) to be installed on your Mac OS.

#### Docker installation on Windows WSL

Nick Janetakis has a well written blog and a Video guide on [how to install Docker on Windows Subsystem Linux](https://nickjanetakis.com/blog/a-linux-dev-environment-on-windows-with-wsl-2-docker-desktop-and-more). Please follow the video/blog guide on how to install Docker on WSL.

### Docker Compose

If you're running **Docker Desktop** you can skip installing `docker-compose` as `docker compose` comes along with Docker Desktop. This applies for both Windows and MacOS users.

If you're using Linux distributions or WSL (without Docker Desktop), you will still need to install the latest `docker compose` and the [installation steps](https://docs.docker.com/compose/install/linux/#install-using-the-repository) are similar.

All prerequisites are now satisfied.

**Let's begin by cloning reNgine-ng**.

## Installation

You can follow the [Quick Install reNgine-ng guide](quick)

> [!CAUTION]
> Please note, while running any `make` command, you must be inside the rengine/ directory.

### Build reNgine-ng

By default rengine-ng images are pre-built, but you can choose to build reNgine-ng, from the install.sh script or by using the following command

```bash
sudo make build
```

The build process is a lengthy process and expected to take some time.

> [!TIP]
> Thanks to [Baptiste MOINE](https://github.com/Creased) for sending the PR that made build process so much simpler.

### Run reNgine-ng

Once the install script is finished with no errors, we're good to run reNgine-ng.
At the end of the installation process, reNgine is up

**reNgine-ng can now be accessed from <https://127.0.0.1>, https://your_local_address or if you're on the VPS https://your_vps_ip_address**
It should be displayed at the end of the install process.

### Registering an account

You will need to create a username and password in order to login to the reNgine-ng. To register reNgine-ng, please run the following command

```bash
sudo make superuser_create
```

You will now be prompted with some personal details(optional), username and password. **We highly recommend that you set a strong password for reNgine-ng.**

![username](static/username.png)

You may now login to the reNgine-ng web portal using the username and password that you just provided.

### Checking logs

If you need to observe the logs, it can be done so by running the command

```bash
sudo make logs
```

> [!NOTE]
> If you encounter any issues while setup or scan, we advice you to [raise an issue in Github](https://github.com/Security-Tools-Alliance/rengine-ng/issues) and attach the log. While raising any new issues on Github, it is also advised that you to look for any open issues on Github as well.

### Stopping reNgine-ng

If you wish to stop the reNgine-ng, it can be done so by using the command

```bash
sudo make stop
```

### Restarting reNgine-ng

If you want to stop and restart reNgine-ng use the command:

- To only stop and restart

    ```bash
    sudo make restart
    ```

- To destroy containers and restart (no data will be lost but destroy and recreate a container could help fix bugs or configuration problems (like environment vars update ...)

    ```bash
    sudo make restart COLD=1
    ```

### Removing all reNgine-ng Data

If you wish to delete all your recon data, it can be done using

> [!CAUTION]
> This is a irreversible process and once pruned, you may never get back your recon data.
    Use with caution.

```bash
sudo make prune
```
