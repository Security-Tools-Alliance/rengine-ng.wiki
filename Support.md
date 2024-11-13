# reNgine-ng Troubleshooting Guide

## Table of Contents
- [General Troubleshooting Tips](#general-troubleshooting-tips)
- [Common Issues and Solutions](#common-issues-and-solutions)
  - [Celery Permission Errors](#celery-permission-errors)
  - [Tool Configuration Issues](#tool-configuration-issues)
- [Installation Issues](#installation-issues)
  - [Certificate Generation Errors](#certificate-generation-errors)
  - [Celery Container Not Starting](#celery-container-not-starting)
- [Scanning Issues](#scanning-issues)
  - [Empty URLs File](#empty-urls-file)
  - [Rate Limiting Issues](#rate-limiting-issues)
  - [Nuclei Scanning Problems](#nuclei-scanning-problems)
- [Ollama Model Download Issues](#ollama-model-download-issues)
  - [Web Interface Download Failure](#web-interface-download-failure)
  - [Common Issues & Solutions](#common-issues--solutions)

---

Here's a comprehensive troubleshooting wiki for reNgine-ng based on the support channel discussions:

## General Troubleshooting Tips
[↑ Back to top](#table-of-contents)

1. Check logs:
```bash
make logs
make logs | grep celery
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

## Common Issues and Solutions
[↑ Back to top](#table-of-contents)

### Celery Permission Errors

**Error:**
```bash
celery-1 | Error: Invalid value for '-A' / '--app':
celery-1 | Unable to load celery application.
celery-1 | While trying to load the module reNgine.tasks the following error occurred:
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

### Volume Permission Issues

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

# Fix tools permissions
docker exec -it --user root rengine-celery-1 /bin/bash
chown -R rengine:rengine /home/rengine/tools
exit
```

### Tool Configuration Issues

**Error:**
```bash
Error: could not find config file at /home/rengine/.config/subfinder/config.yaml
```

**Solution:**
```bash
# Create config directory
docker exec -it --user rengine rengine-celery-1 /bin/bash
mkdir -p ~/.config/subfinder/
touch ~/.config/subfinder/config.yaml
exit

# Restart celery
docker-compose restart celery
```

For any persistent issues, you can check the logs:
```bash
# Check web logs
docker-compose logs web

# Check celery logs
docker-compose logs celery

# Check celery beat logs
docker-compose logs celery-beat
```


## Installation Issues
[↑ Back to top](#table-of-contents)

### Certificate Generation Errors
**Problem**: Certificate generation fails during installation

**Solution**: 
```bash
cd ./docker
docker buildx build -t ghcr.io/security-tools-alliance/rengine-ng:rengine-certs-v2.1.0 -f ./certs/Dockerfile ./certs
```

### Celery Container Not Starting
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

## Scanning Issues
[↑ Back to top](#table-of-contents)

### Empty URLs File
**Problem**: urls_unfurled.txt is empty causing Nuclei scans to fail

**Solutions**:
- Verify scan engine configuration
- Check target URL format (avoid www prefix)
- Ensure subdomain discovery tools are enabled

### Rate Limiting Issues
**Problem**: Directory fuzzing ignores rate limits

**Solution**: 
- Configure rate limits per tool in scan engine
- Use recommended default values

### Nuclei Scanning Problems
**Problem**: No vulnerabilities found or scan fails

**Solutions**:
- Update Nuclei templates
```bash
# Access celery container as rengine user
docker exec -it rengine-celery-1 /bin/bash

# Update Nuclei templates
nuclei -update-templates
```

- Check scan engine configuration
- Verify target accessibility
- Review logs for errors

## Access & Security

### SSL/HTTPS Issues
**Problem**: SSL certificate problems

**Solutions**:
1. Rebuild proxy container:
```bash
cd ./docker
docker buildx build -t ghcr.io/security-tools-alliance/rengine-ng:rengine-proxy -f ./proxy/Dockerfile ./proxy
```

2. Configure custom SSL certificates

### Remote Access Setup
**Problem**: Securely accessing remote instance

**Solutions**:
1. SSH Tunnel:
```bash
ssh -L 8443:localhost:443 user@rengine-ng-server -N
```
2. Use WireGuard VPN
3. Configure proper firewall rules

## Version Upgrade Guide

### 2.0.7 to 2.1.0 Upgrade
1. Backup .env file
2. Switch to release branch:
```bash
git checkout release/2.1.0
git pull origin release/2.1.0
```
3. Copy .env-dist to .env and update credentials
4. Run installation:
```bash
sudo ./install.sh
```
5. Fix permissions
6. Start services:
```bash
make up
```

Je vais ajouter une section sur le dépannage des erreurs de téléchargement de modèles Ollama :

## Ollama Model Download Issues
[↑ Back to top](#table-of-contents)

### Web Interface Download Failure

**Problem**: Unable to download language models through the web interface

**Error**: Download fails or times out when trying to pull models like llama2 or codellama

### Solution: Direct Docker Container Download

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

### Common Issues & Solutions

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