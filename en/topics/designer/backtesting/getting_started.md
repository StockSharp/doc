# Getting started

For instance, the SMA strategy example will be considered.

To run the test on the history, you shall select a strategy, the scheme of which will be tested on the history. The strategy is selected on the [Schemas](../user_interface/schemas.md) panel in the strategy folder, by double clicking on the strategy of interest.

Before testing, load market data (instruments, candles, tick trades and\/or order books). This is described in [Market data storage](../market_data_storage.md).

When switching to the tab with a strategy, the **Backtest** tab automatically opens in the **Ribbon**. Set the testing period on this tab (**From** and **To**), select the instrument in the **Security** field, and in the **Storage** and **Format** fields select the market data storage ([Market data storage](../market_data_storage.md)) and the format it is written in.

The following parameters are used in the example with the SMA strategy:

1. BTCUSDT@BNBFT instrument
2. Period from March 1, 2024 to March 31, 2024
3. A storage into which the candles of this instrument for this period have been downloaded
4. Storage format - **Binary**

The strategy itself builds two moving averages — **SMA 10** and **SMA 80** — on five-minute candles and trades the volume set by the **Vol = 1** cube in the scheme.

![Designer An example of backtesting 00](../../../images/designer-example-of-backtesting-00.png)

After setting up all the required parameters, start up the strategy testing by clicking the ![Designer Interface Backtesting 01](../../../images/designer-interface-backtesting-01.png) button.

During or after the testing you can view charts and tables with the testing information.

![Designer An example of backtesting 02](../../../images/designer-example-of-backtesting-02.png)

The graph shows that the trades take place at the intersection of moving averages, as planned by the strategy.

![Designer An example of backtesting 03](../../../images/designer-example-of-backtesting-03.png)

The **Positions (chart)** chart shows that the strategy position moves between 0 and 1: the strategy buys when the short average crosses the long one from below upwards, and closes the position on the opposite crossing.

![Designer An example of backtesting 04](../../../images/designer-example-of-backtesting-04.png)

The **P&L** chart shows how the profit and loss of the strategy changed over the test, as well as the commission.

## How to compare two runs

Fix the period, series, instrument, and initial volume. Record the time and price of the first fill, the number of trades, and the position at the end of the backtest. Change only the period of the short moving average. Wait for the completion of the second backtest and compare the same metrics.

On the chart, first find the candle where the lines have changed their relative position. Then, in the trades table, locate the first fill after the signal. Based on a single intersection point, it is impossible to determine either the actual entry price or the result of the second run.

## Compare two moving average periods

Run the **Sma** on minute-level data `SBER@MICEX` for December 2, 2021, with periods 10 and 80. For the five-minute source, check the boxes **Only formed** and **Smaller time frame**. Record the time of crossover, execution price, and remaining position.

Change only 10 to 5. In the tutorial, both backtests end with a position of +1. With a volume of 1 and zero commission, the results are 1.63 and 1.24 respectively. To verify, return the period to 10 and rerun the test. When [exporting](../export_import/export.md), also save the simulation conditions if you want to reproduce the results in another application.

![Two moving averages crossing in the selected period](../../../images/designer-sma-comparison.png)

## Recommended content

[Live execution](../live_execution/getting_started.md)
