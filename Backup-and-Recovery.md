# Backup and Recovery

Raid Ledger automatically manages database backups to protect your data.

## Automatic Backups

### Daily Backups

A `pg_dump` runs every night at 2 AM and stores compressed `.dump` files:

```
/data/backups/daily/
```

Backups older than 30 days are automatically deleted.

The same job also writes an **uploads archive** beside each dump (`raid_ledger_<timestamp>.uploads.tar`): a plain `tar` of `/data/uploads` — member uploads, hub media, feedback screenshots and branding. The newest 7 are kept. Restoring a backup in the app restores the **database only**; put uploads back by extracting the matching archive into `/data` while the app is stopped.

### Pre-Migration Snapshots

Every time the app starts (whether or not migrations are pending), a snapshot is saved before migrations run:

```
/data/backups/migrations/
```

Only the newest 10 snapshots are kept (pruned at startup and by the nightly job). Safety snapshots taken before an in-app restore or factory reset (`pre_restore_*`, `pre_factory-reset_*`) are never pruned — delete them by hand in **Admin → Settings → General → Backups**.

## Accessing Backups

### List Available Backups

```bash
# Daily backups
docker exec raid-ledger ls /data/backups/daily/

# Migration snapshots
docker exec raid-ledger ls /data/backups/migrations/
```

### Copy a Backup to the Host

```bash
docker cp raid-ledger:/data/backups/daily/raid_ledger_2024-01-15_020001.dump ./restore.dump
```

## Restoring a Backup

### From a Custom-Format Dump

```bash
pg_restore --host localhost --port 5432 --username user --dbname raid_ledger \
  --no-owner --no-privileges ./restore.dump
```

### Full Restore Process

1. Stop the application
2. Drop and recreate the database (or use a fresh container)
3. Restore from the dump file
4. Restart the application — migrations will run automatically if needed

## Backup Preservation

Both development (`deploy_dev.sh --fresh`) and production (`deploy_prod.sh --fresh`) fresh resets automatically preserve and restore the `/data/backups/` directory across the volume wipe. Your backup history is never lost during a fresh reset.

## Best Practices

- **Test restores periodically** — Verify your backups work by restoring to a test environment
- **Copy critical backups off-server** — Docker volumes are local to the host; copy important backups to external storage
- **Monitor disk space** — Daily backups accumulate; ensure sufficient disk space
- **Copy a migration snapshot off-server before an update** — only the newest 10 are kept, so a run of restarts can rotate out the one from before a bad update; the daily dumps are the fallback

## Next Steps

- [Updating](Updating) — Update to the latest version
- [Configuration Reference](Configuration-Reference) — All settings
- [Troubleshooting](Troubleshooting) — Common issues
