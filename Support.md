# 🔧 reNgine-ng Troubleshooting Guide

From **reNgine-ng 3.0**, scans are run by **Secator** (workflows, scans, tasks); the old Celery-based scan engine is no longer used. Legacy scan and subscan results remain visible in the UI for **consultation only**. Sections below that refer to **Celery** or the **rengine-celery** container apply to 2.x or historical setups only.

## 📑 Table of Contents
- [General Troubleshooting Tips](#general-troubleshooting-tips)
- [Common Issues and Solutions](#common-issues-and-solutions)
  - [Tool Configuration Issues](#tool-configuration-issues)
- [Installation Issues](#installation-issues)
  - [Certificate Generation Errors](#certificate-generation-errors)
  - [ARM64](#arm64)
- [Celery (archived)](#celery-archived)
  - [Celery Permission Errors](#celery-permission-errors)
  - [Celery Container Not Starting](#celery-container-not-starting)
- [Scanning Issues](#scanning-issues)
  - [Empty URLs File](#empty-urls-file)
  - [Rate Limiting Issues](#rate-limiting-issues)
  - [Nuclei Scanning Problems](#nuclei-scanning-problems)
- [Scheduled scans not running](#scheduled-scans-not-running)
- [Version Upgrade Guide](#version-upgrade-guide)
- [Remote debugging (debugpy)](#remote-debugging-debugpy)
- [Ollama Model Download Issues](#ollama-model-download-issues)
  - [Web Interface Download Failure](#web-interface-download-failure)
  - [Common Issues & Solutions](#common-issues--solutions)

---

Here's a comprehensive troubleshooting wiki for reNgine-ng based on the support channel discussions:

## 💡 General Troubleshooting Tips
[↑ Back to top](#table-of-contents)

1. Check logs:
```bash
make logs
make logs | grep web
```

2. Verify permissions:
```bash
sudo docker run --rm -v rengine_tool_config:/data alpine sh -c "ls -lh /data"
```

3. Clean installation (container, volumes, images ...):
```bash
./scripts/uninstall.sh
```

4. Use debug mode:
```bash
make dev_up
```

## 🐛 Remote debugging (debugpy)
[↑ Back to top](#table-of-contents)

When **`UI_REMOTE_DEBUG=1`** and **`UI_REMOTE_DEBUG_PORT`** are set (e.g. 5678), the application starts a debugpy server so you can attach from an IDE (e.g. VS Code) for remote debugging.

| Variable | Default | Description |
|----------|---------|-------------|
| `RENGINE_DEBUG_HOST` | `127.0.0.1` | Host to bind the debugger to. Use `0.0.0.0` to attach from another machine. |
| `UI_REMOTE_DEBUG_PORT` | `5678` | Port the debugger listens on. |

The debugger binds to **`127.0.0.1`** by default (localhost only). If you need to attach from another machine, set **`RENGINE_DEBUG_HOST=0.0.0.0`** in your environment.

## ⚠️ Common Issues and Solutions
[↑ Back to top](#table-of-contents)

### 📁 Volume Permission Issues

**Error:**
```bash
PermissionError: [Errno 13] Permission denied: '/home/rengine/scan_results'
```

**Solution:**
```bash
# Fix scan_results permissions
docker exec -it --user root rengine-celery-1 /bin/bash
chown -R rengine:rengine /home/rengine/scan_results
exit
```



## 🗄️ Celery (archived)
[↑ Back to top](#table-of-contents)

> **Note:** As of 3.0, reNgine-ng no longer uses Celery for scans; Secator runs all new scans. The following sections apply only to **2.x or legacy** Celery-based worker setups. Kept for reference when troubleshooting old deployments or when viewing Legacy scan history.

### 🔴 Celery Permission Errors

**Error:**
```bash
celery-1 | Error: Invalid value for '-A' / '--app':
celery-1 | Unable to load celery application.
celery-1 | While trying to load the module reNgine-ng.tasks the following error occurred:
celery-1 | PermissionError: [Errno 13] Permission denied: '/home/rengine/rengine/secret'
```

**Solution:**
```bash
# Access container as root
docker exec -it --user root rengine-celery-1 /bin/bash

# Fix permissions
chown -R rengine:rengine /home/rengine/rengine

# Exit container
exit

# Restart container
docker restart rengine-celery-1
```

### 🐳 Celery Container Not Starting

**Problem**: Celery container fails to start or takes too long

**Causes**:
- Permission issues with volumes
- Wrong user/group IDs
- Missing secret directory

**Solutions**:
1. Fix volume permissions:
```bash
sudo docker run --rm -v rengine_tool_config:/data alpine sh -c "chown -R 1000:1000 /data"
sudo docker run --rm -v rengine_wordlist:/data alpine sh -c "chown -R 1000:1000 /data"
```

2. Verify user has correct GID (1000)

---

## 📦 Installation Issues
[↑ Back to top](#table-of-contents)

### 🔐 Certificate Generation Errors
**Problem**: Certificate generation fails during installation

**Solution**: 
```bash
cd ./docker
docker buildx build -t ghcr.io/security-tools-alliance/rengine-ng:rengine-certs-v2.1.0 -f ./certs/Dockerfile ./certs
```

## 📱 ARM64
[↑ Back to top](#table-of-contents)

### 📋 ARM64 Installation in v2.1.0

**Problem**: Installation fails due to architecture mismatch

**Solution**:

### 🔨 Build images
- Choose build images while installing but :
  - Change Infoga URL in the Celery Dockerfile and launch .install.sh again, it should work
  - It's a known bug fixed in the 2.1.1 release, upgrade
  - https://github.com/Security-Tools-Alliance/rengine-ng/pull/276/files

### 📥 Prebuilt images
- If you wanna try prebuilt-image for arm (available from install only in 2.1.1+), try this command before launching install.sh with prebuilt images
```sh
make pull
```


- Launch install again and choose prebuilt, it should not download images and start container.

## 🔒 Access & Security

### 🔐 SSL/HTTPS Issues
**Problem**: SSL certificate problems

**Solutions**:
1. Rebuild proxy container:
```bash
cd ./docker
docker buildx build -t ghcr.io/security-tools-alliance/rengine-ng:rengine-proxy -f ./proxy/Dockerfile ./proxy
```

2. Configure custom SSL certificates

### 🌐 Remote Access Setup
**Problem**: Securely accessing remote instance

**Solutions**:
1. SSH Tunnel:
```bash
ssh -L 8443:localhost:443 user@rengine-ng-server -N
```
2. Use WireGuard VPN
3. Configure proper firewall rules

## 📅 Scheduled scans not running
[↑ Back to top](#table-of-contents)

If scheduled scans never run or stop running, follow these steps. Scheduling is driven by a **CRON job** inside the **web** container (see [Scanning targets — How scheduling works](usage-scan-target#how-scheduling-works-for-operators)).

**1. Find the web container name**

```bash
docker ps
```

Use the web container name (e.g. `rengine-web-1`) in the commands below.

**2. Check that the crontab contains the scheduling job**

```bash
docker exec rengine-web-1 crontab -l
```

You should see exactly one line ending with `# run_scheduled_scans`:

```cron
* * * * * /home/rengine/run_scheduled_scans.sh   # run_scheduled_scans
```

If the line is missing, install it:

```bash
docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py ensure_scheduled_scans_cron
```

**3. Check the wrapper script**

```bash
docker exec rengine-web-1 cat /home/rengine/run_scheduled_scans.sh
```

The script should run `manage.py run_scheduled_scans` from the app directory. If the file is missing or wrong, restart the web container so the entrypoint recreates it (or run `ensure_scheduled_scans_cron` after fixing the image).

**4. Run a dry-run to see which schedules would run**

```bash
docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py run_scheduled_scans --dry-run
```

This prints which schedules are due without executing them. If nothing is listed, no schedule is due yet (check `next_run` and timezone) or no schedule is enabled.

**5. Run the command manually**

```bash
docker exec rengine-web-1 poetry run -C /home/rengine/rengine python3 manage.py run_scheduled_scans
```

If this triggers scans correctly but cron does not, the cron daemon may not be running inside the container or the crontab may be wrong. Restart the web container and re-check step 2.

**6. Verify schedules in the UI**

In **Targets** or **Engine** (legacy scan engine section, consultation only in 3.0), confirm that the schedule is **enabled** and that **next run** is in the future (or past, if it should have run). For periodic schedules, the next run is computed from the frequency; for clocked (one-off) schedules, it is the chosen date/time.

**7. Check web container logs**

```bash
docker logs rengine-web-1
```

Look for errors when the cron job runs (every minute) or when you run `run_scheduled_scans` manually.

## 🔄 Version Upgrade Guide
[↑ Back to top](#table-of-contents)

For upgrading or updating reNgine-ng (including 2.0.x to 2.1.x and 2.1.0 to 2.1.1+), see [Updating reNgine-ng](Installation#updating-rengine-ng) in the Installation guide.

## 🤖 Ollama Model Download Issues
[↑ Back to top](#table-of-contents)

### 🖥️ Web Interface Download Failure

**Problem**: Unable to download language models through the web interface

**Error**: Download fails or times out when trying to pull models like llama2 or codellama

### 📥 Solution: Direct Docker Container Download

1. Access the Ollama container:
```bash
docker exec -it rengine-ollama-1 bash
```

2. Download the model directly using Ollama CLI:
```bash
ollama pull llama2
# or for code specific tasks
ollama pull codellama
```

3. Verify model installation:
```bash
ollama list
```

### ❓ Common Issues & Solutions

1. **Insufficient Storage**
- Check available space:
```bash
docker exec -it rengine-ollama-1 df -h
```

- Clean up unused models:
```bash
ollama rm <model_name>
```

2. **Network Timeout**
- Download with retry:
```bash
while ! ollama pull llama2; do echo "Retrying..."; sleep 5; done
```

3. **Memory Constraints**
- Verify container memory limits:
```bash
docker stats rengine-ollama-1
```

- Adjust memory allocation in docker-compose if needed:
```yaml:docker-compose.yml
services:
  ollama:
    deploy:
      resources:
        limits:
          memory: 16G
```

4. **Model Verification**
After download, test the model:
```bash
ollama run llama2 "Hello, are you working?"
```

Remember that model downloads can be large (several GB) and may require significant bandwidth and storage space. Always ensure your system meets the minimum requirements for the specific model you're trying to use.