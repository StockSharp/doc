# Market data storage

Terminal uses market data storage to work with instruments, candles, tick trades and order books. The shared Designer guide explains selecting instruments and viewing or downloading their history.

See 

[Market data storage](../designer/market_data_storage.md)

## Checking another folder or format

Fix the original settings pair, disk, and storage format. Select one instrument from a trading venue, one day, and one data type. For candles, additionally verify the interval.

Keep the same storage drive and change only the data format. Restore the original format, then select a different drive. An empty table may mean the selected location contains no records of this type. Changing the format does not move data.

Compare the overall range of two time series by open price, close price, and volume. In the control example, 60-minute candles matched, although the rest of the day was present only in the first catalog. Restore the original settings and verify the period boundaries.
