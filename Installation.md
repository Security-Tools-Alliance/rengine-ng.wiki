# reNgine NG installation for Hackers

This section aims to answer some of the most frequently asked questions on installing reNgine NG.

> [!CAUTION]
> It is recommended that you follow each steps to avoid encountering any errors/issues during the setup.

This guide is divided into several sections based on the frequently asked questions:

- [Running reNgine NG on local machine](#running-rengine-on-local-machine)
- [Running reNgine NG on VPS](#running-rengine-on-vps)
- [Running reNgine NG with your own managed database](#running-rengine-with-your-own-managed-database)

## ⚡ Quick Installation

If you are on Ubuntu/VPS/Linux, install script is provided for quick installation.

Follow [⚡ Quick Installation instructions](/install/quick.md).

## Running reNgine NG on local machine

Running reNgine NG on local machine is a very straight forward process. You'll neeed `docker`, `docker-compose` and `make` to build and run reNgine NG on local machine.

> [!TIP]
> If you are using Ubuntu or Kali as your base OS and wish to run reNgine NG on it, you may skip the prerequisites section, installation script is provided with this project that takes care of installing docker and its dependencies. [Quick Installation](quick-install)

[Quick Install reNgine NG on Ubuntu or Kali](/install/quick.md)

[Installing reNgine NG on Windows or Mac](/install/detailed.md)


## Running reNgine NG on VPS

While the installation step should be very similar across all VPS providers, an example of running reNgine NG on DigitalOcean is provided.

[How to Install reNgine NG on DigitalOcean or any VPS](/install/vps.md)


## Running reNgine NG with your own managed database

It is a good idea to run reNgine NG using managed database, or remote database.

Find [how to use reNgine NG with managed/remote database](/install/remotedb.md)

# Updating reNgine NG


> [!TIP]
> You can always update reNgine NG to the latest release unless otherwise [stated in the changelog](/changelog).
>
> [Please ensure backwards compatibility before updating reNgine NG.](/changelog/#backwards-compatibility-check)

> [!WARNING]
> Like major release 1.0, reNgine NG is not backwards compatible. This is due to many changes added in reNgine NG and to skip worrying about django migrations and other configuration issues, sometimes (some major releases) may not be backwards compatible.
> 
> In this case, please do not update/upgrade reNgine NG. Please do a fresh installation.

## ⚡ Quick Update

Updating is as simple as running the following command:

1. Go to your reNgine NG root directory.
    ```bash
    cd script
    sudo ./update.sh
    ```
2. Follow the update prompts

3. Rebuild the latest changes
    ```bash
    make build
    ```

4. Start reNgine NG services
    ```bash
    make up
    ```

# Uninstalling reNgine NG

Uninstall script for reNgine NG is provided with project.

Go to your reNgine NG root directory.

```
cd script
```

```
sudo ./uninstall.sh
```

Thank you for using reNgine NG.

If you no longer wish to use reNgine NG for your recon, please consider using these related projects.

- [ReconFTW](https://github.com/six2dez/reconftw#sample-video)
- [Reconmap](https://github.com/reconmap/reconmap)