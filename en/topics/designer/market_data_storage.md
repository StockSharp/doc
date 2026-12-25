# Market data storage

The same strategy can be pointed to [different data stores](market_data_storage/getting_started.md). Before comparing results, ensure that the folder roots are different, and that the required date and data type are marked in both calendars. To load data from Hydra, start with [one full day](market_data_storage/download_market_data.md).

The historical data storage is designed to load market data (instruments, candles, tick trades and order books) from various sources and store them in a local or remote storage. [Designer](../designer.md) can use sources of both historical and real-time data ([Connectors](../api/connectors.md)). Further, the stored information is available for use by trading strategies.

To open the **Market data** tab, switch to the **Common** tab and click the **Market data** button. The **Market data** area is divided into three areas. The left area contains the list of all received instruments, from all sources that have ever been connected. The central areas contain the active instruments. Using these instruments, you can download or view the downloaded history. The right area displays the available data for the instrument selected in the central zone, and you can also download data using the selected instrument.

![Designer Repository of historical data 00](../../images/designer-repository-of-historical-data-00.png)

In **Active**, select the instrument you want to inspect. Choose the historical data store on the right or [create one](market_data_storage/getting_started.md). The panel shows which data the store contains for the selected instrument.

## How to choose a day for testing

Open the market data panel. Select the storage drive, the data format, the instrument and its venue. Find the series in the calendar and check the date on that row. A day with daily candles may have no minute candles.

Go to the backtest settings and specify the period separately. The calendar shows data availability, while the calculation boundaries are set by the strategy. Upon re-running, ensure that the interval in the **Candles** block matches the verified series or that an available source for construction is selected.

## Recommended content

[Getting started](market_data_storage/getting_started.md)
