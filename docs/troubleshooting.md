# Troubleshooting

## SQLite backup fails with "Error: disk I/O error"

Starting with v1.27.0, the backup script no longer ignores a failed SQLite backup, so an error like this now stops the whole backup:

```text
backup vaultwarden sqlite database
Error: disk I/O error
backup vaultwarden sqlite database failed
```

The usual cause on older hosts is an old Docker engine (or host `libseccomp`) that is not fully compatible with newer Alpine/SQLite images. See issue [#257](https://github.com/ttionya/vaultwarden-backup/issues/257).

Try these steps:

1. Update Docker on the host to a current release and restart the container.
2. Make sure the host has enough free disk space and that the mounted data volume is writable by the container user.
3. Check that the container clock is correct. An unreliable clock can also make SQLite report I/O errors; see [CRON not working on ARM devices](arm-cron-troubleshooting.md).

If the error persists, run the backup manually and include the full container logs and your host Docker version when reporting the problem:

```sh
docker exec vaultwarden_backup bash /app/backup.sh
```
