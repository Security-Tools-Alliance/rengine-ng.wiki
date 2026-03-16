# Redis – Production host configuration

reNgine-ng uses **Redis** for Django Channels (WebSocket), the Secator Celery broker and result backend, and optional cache. This page describes **host-level configuration** recommended for production so Redis stays stable and does not restart under memory pressure.

## Production: enable memory overcommit (sysctl)

Redis uses `fork()` for RDB persistence. On Linux, if **memory overcommit** is disabled, background saves can fail and Redis may crash or restart. Enable it on the **host** (VM or bare metal) that runs the Redis container.

### Temporary (until reboot)

```bash
sudo sysctl vm.overcommit_memory=1
```

### Permanent (recommended)

**Debian / Ubuntu** (and most Linux): use a drop-in file in `/etc/sysctl.d/` so the setting is applied at boot and survives updates:

```bash
echo "vm.overcommit_memory = 1" | sudo tee /etc/sysctl.d/99-redis-overcommit.conf
sudo sysctl -p /etc/sysctl.d/99-redis-overcommit.conf
```

**Alternative** (single file): append to `/etc/sysctl.conf` then run `sudo sysctl -p` or reboot:

```bash
echo "vm.overcommit_memory = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Verify

```bash
sysctl vm.overcommit_memory
# Expected: vm.overcommit_memory = 1
```

See [jemalloc issue #1328](https://github.com/jemalloc/jemalloc/issues/1328) and Redis documentation for background.

## Project Redis configuration (`docker/redis/redis.conf`)

The stack runs Redis with an explicit config file so that:

- The "no config file specified" warning is removed.
- Memory and eviction are bounded (see below).
- You can change settings without rebuilding the image: the file is **mounted as a volume** in `docker-compose.yml`. Edit `docker/redis/redis.conf` on the host, then restart the Redis container (`docker compose restart redis`) for changes to apply.

### Options used

| Option | Value | Purpose |
|--------|--------|--------|
| `bind` | `0.0.0.0` | Listen on all interfaces (container network). |
| `port` | `6379` | Default Redis port. |
| `save` | `900 1` | RDB: save after 900 s if at least 1 key changed. Set `save ""` to disable persistence. |
| `maxmemory` | `2gb` | Hard limit; prevents unbounded growth. |
| `maxmemory-policy` | `allkeys-lru` | Evict least recently used keys when the limit is reached. |
| `loglevel` | `notice` | Standard production logging. |
| `timeout` | `300` | Close idle client connections after 300 seconds. |
| `tcp-keepalive` | `60` | Keep TCP connections alive. |

Adjust `maxmemory` to your host RAM; Channels and Celery need enough space for active queues and result keys.

## Optional: limiting Redis memory growth (custom setup)

If you run Redis outside the project image and it uses too much RAM, set a memory limit and eviction policy in your own `redis.conf` or via command-line options:

- `maxmemory <bytes>` — e.g. `maxmemory 2gb`
- `maxmemory-policy allkeys-lru` — evict least recently used keys when the limit is reached

## Monitoring Redis

From the host, use `redis-cli` inside the Redis container (default container name: `rengine-redis-1`):

```bash
# Ping and basic info
docker exec rengine-redis-1 redis-cli ping
docker exec rengine-redis-1 redis-cli info
docker exec rengine-redis-1 redis-cli info memory

# Interactive CLI
docker exec -it rengine-redis-1 redis-cli
```

Inside `redis-cli`: `INFO`, `INFO memory`, `INFO stats`, `CLIENT LIST`, `DBSIZE`, `CONFIG GET maxmemory`. Use `MONITOR` to stream all commands (expensive; avoid long runs in production).

### Celery result expiration (TTL)

Task results are stored under keys like `celery-task-meta-<task_id>`. The expiry is set by `SECATOR_CELERY_RESULT_EXPIRES` (e.g. `3600` = 1 hour in the project's compose). To see how long a result key has until it expires:

```bash
docker exec rengine-redis-1 redis-cli KEYS "celery-task-meta-*"
docker exec rengine-redis-1 redis-cli TTL "celery-task-meta-<task_id>"
```

`TTL` returns seconds left (> 0), `-1` (no expiry), or `-2` (key missing or already expired).

## Restarts and "Redis is loading the dataset in memory"

If Redis restarts often (e.g. after OOM or healthcheck failures), it will spend ~20–30 seconds loading the RDB. During that time clients receive `BusyLoadingError`. The application retries WebSocket sends; fixing restarts (overcommit, sufficient RAM, stable healthchecks) reduces how often this happens.
