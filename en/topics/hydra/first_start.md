# First start

At the first start, Hydra offers to select data sources. Later, the same window is opened with the **Sources** button on the toolbar or from the **File** menu.

![Sources • ByBit](../../images/hydra-source-add.png)

Mark the required sources — you can click both the check box and the name. The filters on the left narrow the list: board, data type, price; the **Find** field searches by name. For example, mark **ByBit** and click **Add selected**.

Next, the same kind of window opens with utilities — tasks that do not download data but work with data already downloaded: scheduled import and export, conversion, backup to the cloud. For more details, see the [Utilities](tasks.md) section. If you do not need utilities yet, click **Cancel**.

![Hydra utilities window](../../images/hydra-tasks.png)

For each added source, Hydra asks whether to enable it now. An enabled source downloads data when the **Start** button is pressed; a disabled one is skipped. Answer **Yes**.

The source appears on the **Tasks** panel on the left, and its panel opens in the center: the instruments table, below it the settings of the received data, and on the right the connection settings.

![ByBit • Securities, Connection](../../images/hydra-quick-start-01.png)

## Instruments

> [!TIP]
> Data is downloaded only for the instruments added to the source.

Right after the source is added, it has only the service instrument **ALL@ALL** — "all instruments of the source". It is used to download the data that the source can provide for all its instruments at once. For example, let's add the BTCUSDT spot pair.

1. Click the **Add securities** ![hydra add](../../images/hydra-add.png) button above the instruments table. A selection window opens: on the left are the instruments Hydra knows, on the right are the ones selected for the source.

   ![Select securities](../../images/hydra-securities.png)

2. If the security is missing from the list on the left, click **Download**. To request matching securities, clear **All** and enter **BTCUSDT** in **Code**.

   ![Download securities • Code BTCUSDT](../../images/hydra-securities-choose-all.png)

   For a number of sources, instead of the whole list, you can [specify](prepare_for_download/instruments_list.md) the instruments you need.

3. Click **OK**. When the search finishes, Hydra reports how many securities it added. The counter shows the number visible with the current filters and the total known to Hydra. Select **ByBit only** to show securities obtained by this task.

   ![ByBit • Securities](../../images/hydra-security-full-list.png)

4. Enter **BTCUSDT** in **Search**. The spot pair and a futures contract can share the same code. For this example, select **BTCUSDT** on the **BBIT** board with the **Cryptocurrency** type.

   ![Search • BTCUSDT / BBIT](../../images/hydra-security-full-list-00.png)

5. Move the instrument to the right with a double-click or the arrow button and click **OK**.

   ![Selected • BTCUSDT / BBIT](../../images/hydra-security-full-list-01.png)

## Data types and period

In the data type list, click **Ticks** and **m5**. This gives you both individual trades and five-minute candles for the same pair.

![Select data types • Ticks, m5](../../images/hydra-type-market-data-choose.png)

Set both **From** and **Until** to download a fixed period. To keep receiving new data after the history download, clear **Until**. Both the source and your license must support real-time data. If the license check fails, Hydra restores the end date.

After **OK**, the instrument appears in the source table. The table is a tree: the instrument row contains its code, and below it are the selected data types with their start and end dates.

![BTCUSDT@BBIT • Ticks, m5](../../images/hydra-choose-market-data.png)

If no data type is selected for an instrument, or its price step, volume step or number of decimal places is not set, the ⚠ icon appears on the left of its row. The tooltip on the icon explains what is missing.

Select a data type row to edit its settings below the table. You can apply the same changes to several selected rows.

- **Data types** — which data to receive. The set depends on the source.

  ![Data types • Candles m5](../../images/hydra-quick-start-02-00.png)

- Open the candle list next to the data type buttons. Select one or more time frames. Choose **Custom** to [define your own candles](prepare_for_download/custom_candles.md).

  ![Candle timeframes • m5](../../images/hydra-quick-start-02.png)

- Adjust **From** and **Until**. For example, select only **m5** to change the candle dates without changing the tick dates.

  Click **Settings** below the table. You can load candles from the source, build them from other data or build only the missing candles. When building candles, choose the input data and price field.

  ![Candles • From, Until, Settings](../../images/hydra-quick-start-02-01.png)

## Downloading

For a quick check, choose one full day. In this example both **m5** dates are December 18, 2026, and ticks are disabled. Click **Start**. Follow the download in the **m5** row. Hydra received 288 five-minute BTCUSDT candles for that day on ByBit. In the status bar, **C** counts incoming candles and **T** counts ticks.

![ByBit • BTCUSDT, m5 • 288 / 288](../../images/hydra-main-start.png)

You can also add [other sources](data_sources/select_source.md).

The downloaded data can be [viewed](working_with_data/view_and_export.md), [candles can be built](working_with_data/candles_generation.md) from it, and it can be [exported](working_with_data/export_data.md) to various formats.

## Why is the counter greater than the number of candles?

The switch on the left enables a task. Click **Start** to begin downloading. If no data arrives, check the dates and make sure the required data type is not disabled. The log at the bottom of the window shows connection details.

![Two spot pairs with five-minute candles in the source task](../../images/hydra-source-two-pairs.png)

In one instrument, over a day without gaps, there are 288 five-minute candles. In the example for two pairs, one day of BTCUSDT was already on disk. On the first launch, 288 ETHUSDT candles arrived, followed by the last BTCUSDT candle. The counter showed 289 messages. On a subsequent restart, only the two most recent candles arrived. The content of both files remained unchanged.

To verify the results, stop the source and open [saved candles](working_with_data/view_and_export/candles.md). Compare the number of unique open times separately for each instrument.

**Watch [video tutorial](videos/first_start.md)**.
