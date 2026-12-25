# Download market-data

To get the historical data for the security, select the required security from the **All securities** list, move it to the **Active** securities list. Set the historical data period, select type and Time Frame for candles and click the **Start** button. All data will be saved in the [Market data storage](../market_data_storage.md).

When the download is finished, its result appears next to the **Start** button: **Done**, **Operation canceled** or **Failed** with the reason of the error.

![Designer Quick start 02](../../../images/designer-quick-start-02.png)

## Load one day of data from Hydra

In Hydra, select the source **Binance-History**, the instrument `BTCUSDT@BNB`, and five-minute candles. For one day, set the date to December 21, 2025, in both boundaries of the task. Disable real-time continuation. Specify a separate folder, binary format, and wait for the loading to complete.

In Designer, open **Market Data**. Select the same root, format, and trading venue. On the required date, check the mark in the **m5** column. Before comparing with the log, convert the times to a single time zone.

![Instrument and data type in a Hydra task](../../../images/designer-hydra-history.png)
