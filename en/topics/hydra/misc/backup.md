# Backup

The [S#](../../api.md) provides functionality for backup of downloaded data to the [Amazon Web Services (AWS)](https://aws.amazon.com/s3/) cloud storage.

For backup purposes, it is required to create and configure an account at AWS, and then to create and configure the "Backup task".

## What to include in a backup

Clarify what needs to be restored. To transfer two days of candle data, preserve the directory structure from the root data folder down to the folders corresponding to each date. Files with the same name from different days must not be combined into a single directory. Record the code with the trading venue, interval, format, size, and checksum for each file.

Market data copies do not automatically transfer source settings and workspace configurations. Check them [in a separate folder](backup/recovery.md) before replacing workspace files.

## Recommended content

[Setup](backup/setup.md)

[Hydra settings](backup/hydra_settings.md)

[Recovery](backup/recovery.md)
