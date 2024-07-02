# reNgine-ng installation for Hackers

This section aims to answer some of the most frequently asked questions on installing reNgine-ng.

> [!CAUTION]
> It is recommended that you follow each steps to avoid encountering any errors/issues during the setup.

This guide is divided into several sections based on the frequently asked questions:

- [Running reNgine-ng on local machine](#running-rengine-ng-on-local-machine)
- [Running reNgine-ng on VPS](#running-rengine-ng-on-vps)
- [Running reNgine-ng with your own managed database](#running-rengine-ng-with-your-own-managed-database)

## ⚡ Quick Installation

If you are on Ubuntu/VPS/Linux, install script is provided for quick installation.

Follow [⚡ Quick Installation instructions](quick).

## Running reNgine-ng on local machine

Running reNgine-ng on local machine is a very straight forward process. You'll neeed `docker`, `docker-compose` and `make` to build and run reNgine-ng on local machine.

> [!TIP]
> If you are using Ubuntu or Kali as your base OS and wish to run reNgine-ng on it, you may skip the prerequisites section, installation script is provided with this project that takes care of installing docker and its dependencies. [Quick Installation](quick)

[Quick Install reNgine-ng on Ubuntu or Kali](quick)

[Installing reNgine-ng on Windows or Mac](detailed)


## Running reNgine-ng on VPS

While the installation step should be very similar across all VPS providers, an example of running reNgine-ng on DigitalOcean is provided.

[How to Install reNgine-ng on DigitalOcean or any VPS](vps)


## Running reNgine-ng with your own managed database

It is a good idea to run reNgine-ng using managed database, or remote database.

Find [how to use reNgine-ng with managed/remote database](remotedb)

# Updating reNgine-ng


> [!TIP]
> You can always update reNgine-ng to the latest release unless otherwise [stated in the changelog](Changelog).
>
> [Please ensure backwards compatibility before updating reNgine-ng.](Changelog#backwards-compatibility-check)

> [!WARNING]
> Like major release 1.0, reNgine-ng is not backwards compatible. This is due to many changes added in reNgine-ng and to skip worrying about django migrations and other configuration issues, sometimes (some major releases) may not be backwards compatible.
> 
> In this case, please do not update/upgrade reNgine-ng. Please do a fresh installation.

## ⚡ Quick Update

Updating is as simple as running the following command:

1. Go to your reNgine-ng root directory.
    ```bash
    cd script
    sudo ./update.sh
    ```
2. Follow the update prompts

3. Rebuild the latest changes
    ```bash
    make build
    ```

4. Start reNgine-ng services
    ```bash
    make up
    ```

# Uninstalling reNgine-ng

Uninstall script for reNgine-ng is provided with project.

Go to your reNgine-ng root directory.

```
cd scripts
```

```
sudo ./uninstall.sh
```

Thank you for using reNgine-ng.

If you no longer wish to use reNgine-ng for your recon, please consider using these related projects.

- [ReconFTW](https://github.com/six2dez/reconftw#sample-video)
- [Reconmap](https://github.com/reconmap/reconmap)