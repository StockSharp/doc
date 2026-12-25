# Recovery

You can restore the data from the storage in two ways:

- To download stored objects from the AWS console. To do this, right-click on the object and select **Download** in the context menu.![Aws3 download](../../../../images/amazon-s3-download-backup.png)

  > [!TIP]
  > This method allows you to download only one object (file) at a time.
- To use the free application [S3 Browser](https://s3browser.com/) for data downloading.

## Check in a separate directory

1. Restore files into an empty folder while preserving directory structure. Compare sizes and checksums with the copy.
2. Specify this folder as a separate disk. If there is no instrument profile in the new profile, run [synchronization](../synchronization.md).
3. In the candle panel, select the restored storage location, the data format and the candle interval. Check both dates. Sort the timestamps in ascending and descending order to compare the first and last candles with the originals.

Two full days of uninterrupted five-minute candles should have 576 distinct opening times. Compare both boundaries in the same time zone. After the check, switch back to your usual storage drive.
