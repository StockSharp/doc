# Create new source

To add your own source, you need to create your own [IMessageAdapter](xref:StockSharp.Messages.IMessageAdapter). How to do this is described in [Creating your own connector](../api/connectors/creating_own_connector.md). After creating, you need to add the resulting dll file to the folder with [Hydra](../hydra.md).

## Test your data source

For the first check, it is sufficient to use an adapter that reads pre-formed candles for one day from a local file. Describe the instrument, trading venue, price step, and volume step. When searching, return matching instruments with the original request identifier and complete the search even if the result is empty.

Process the subscription for the selected interval. Read lines by opening time in UTC and respect the request boundaries. For verification, select one pair and one day in the task.

![Demo CSV source with one candle series and date limits](../../images/hydra-local-feed.png)

Stop the task and review the result through the [candle panel](working_with_data/view_and_export/candles.md). Compare the timestamps of the first and last records, closing prices, and volumes with the original file. Repeat the check for the date for which there are no records in the file.
