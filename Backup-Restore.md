# 💾 Backup & Restore reNgine-ng

## 📦 Simple database backup/restore (recommended)

You can backup and restore the PostgreSQL data directory in one command from the project root. Backups are stored in the `backup/` folder (ignored by git) with a timestamp so they are never overwritten.

**Prerequisites:** run commands from the reNgine-ng repository root. Access to the Docker volume on the host requires `sudo` for `tar` (reading/writing `/var/lib/docker/volumes/...`).

### Create a backup

```bash
make db-backup
```

This briefly stops the database, creates a compressed archive (e.g. `backup/postgres_2025-02-16_143022.tar.gz`), then starts the database again. If `tar` fails, no backup file is kept and the database is restarted.

### List available backups

```bash
make db-list
```

### Restore from a backup

**Option 1 — Choose by number (interactive):**

```bash
make db-restore
```

You will see a numbered list of backups; enter the number to restore.

**Option 2 — Specify the backup by name (without `.tar.gz`):**

```bash
make db-restore BACKUP=postgres_2025-02-16_143022
```

Restore stops the database, replaces the volume data with the backup, then starts the database again.

### Non-standard volume path

If your PostgreSQL volume is not at the default path (`/var/lib/docker/volumes/rengine_postgres_data`), set `PG_VOLUME`:

```bash
make db-backup PG_VOLUME=/path/to/your/volume
make db-restore BACKUP=postgres_2025-02-16_143022 PG_VOLUME=/path/to/your/volume
```

---

## Alternative: logical dump (pg_dumpall)

If you prefer a SQL dump instead of a volume archive:

### Backup/Dump database

```bash
sudo docker exec -t rengine-db-1 pg_dumpall -c -U {DB_USER} > rengine_dump_.sql
```

You will be prompted for a database password. This is not your reNgine-ng login password. Please consider checking your `.env` file.

### Restore from dump

After installation of reNgine-ng, run the following commands:

```bash
sudo docker stop rengine-web-1
sudo docker exec -i rengine-db-1 psql -U {DB_USER} postgres -c "DROP DATABASE rengine;"
sudo docker exec -i rengine-db-1 psql -U {DB_USER} postgres -c "CREATE DATABASE rengine;"
cat {/path/to/rengine_dump_.sql} | sudo docker exec -i rengine-db-1 psql -U {DB_USER} -d rengine
```

Replace the data volumes if you have them, then from the reNgine-ng directory:

```bash
sudo make down
sudo make build
sudo make up
```

---

## Backup data volumes [Optional]

Keep a copy of the following data volumes;
- `rengine_scan_results/` : To keep screenshots
- `rengine_gf_patterns/` : To keep custom gf patterns
- `rengine_nuclei_templates/` : To keep custom nuclei templates
- `rengine_tool_config/` : To keep tools config
- `rengine_wordlist/` : To keep custom wordlists

<p align="right">
Contributed by : <a href="https://github.com/nerrorsec">nerrorsec</a>
</p>
