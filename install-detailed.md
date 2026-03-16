# 🖥️ Installing reNgine-ng on Windows/MacOS

This document aims to provide detailed instructions on setting up and running the **reNgine-ng** on Windows/MacOS.

> [!TIP]
> If you wish to run reNgine-ng on any Debian Linux (like Ubuntu), there is an installation script that will ease your Docker installation and performs the required setup for you. Consider using it, see [Quick Installation](install-quick). You can skip prerequisites **if you are running Ubuntu**.

Make sure that all [prerequisites](installation#-prerequisites) are satisfied.

## 📋 Installation

You can follow the [Quick Install reNgine-ng guide](install-quick)

> [!CAUTION]
> Please note, while running any `make` command, you must be inside the reNgine-ng project directory.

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
At the end of the installation process, reNgine-ng is up

**reNgine-ng can now be accessed from <https://127.0.0.1>, https://your_local_address or if you're on the VPS https://your_vps_ip_address**
It should be displayed at the end of the install process.

> [!WARNING]
> To prevent "CSRF verification failed" errors, set **DOMAIN_NAME** in your `.env` to the hostname or domain you use to access reNgine-ng (e.g. `127.0.0.1`, `localhost`, or your VPS hostname). The value must match how you reach the application in the browser.

### Registering an account

You will need to create a username and password in order to login to the reNgine-ng. To register reNgine-ng, please run the following command

```bash
sudo make superuser_create
```

You will now be prompted with some personal details(optional), username and password. **We highly recommend that you set a strong password for reNgine-ng.**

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
