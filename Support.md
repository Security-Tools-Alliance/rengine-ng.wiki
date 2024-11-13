# reNgine-ng Troubleshooting Guide

Here's a comprehensive troubleshooting wiki for reNgine-ng based on the support channel discussions:

## General Troubleshooting Tips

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

### 1. Celery Permission Errors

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

### 2. Volume Permission Issues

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

### 3. Tool Configuration Issues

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

