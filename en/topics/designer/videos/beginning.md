# Getting Started

On the **Schemas** panel, expand **Backtest** and open the example **Sma**. If there are multiple rows with similar names in the tree, select the one corresponding to the schema. On it, you can see the source of candles, two moving averages, and position entry conditions.

1. In [market data](../market_data_storage.md) find the instrument and the day for which there is a history. Verify the trading venue, format, and available candle intervals.
2. On the **Backtest** tab, select this instrument and storage. To obtain five-minute candles from minute-level data, enable the use of a lower time frame.
3. Click **Start**. Open **Chart** and **Trades**. Compare the trade time with the start time of the candle in which it falls.

On the sample data `SBER@MICEX`, a purchase of one unit at 324.91 occurred on December 2, 2021, at 18:26 Moscow time. With another range, first verify whether there are enough candles for calculating the long-term average.

![Example chart with two moving averages after the backtest](../../../images/designer-first-sma-chart.png)

> [!Video https://www.youtube.com/embed/a212vkiwAaQ]
