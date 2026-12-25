# Emulation

For the first backtest, open **Emulation**. The Shell will read the history from disk and simulate order fills. Connection to a broker is not required.

## Run parameters

1. Click **+** and select the SMA strategy. For your logic, you can [open the code template and start the debugger](../create_strategy.md).
2. Open the gear in the strategy line. In the section **Settings → Parameters**, set the instrument to `BTCUSDT@BNBFT`, the portfolio to `backtest`, volume to 1, candles with 15-minute intervals, and moving averages over 30 and 80 candles. If only part of the list is visible, drag the top panel boundary upward.
3. Open the **History** tab. Select the period from March 1 to March 31, 2024. In the build with American date format, March 2 appears as `3/2/2024`. Verify the date using the calendar to the right of the field.

![SMA portfolio, size, candle interval and periods](../../../images/shell-emulation-settings.png)

## Where to find historical data

For the example, [StockSharp.Samples.HistoryData 5.0.3](https://www.nuget.org/packages/StockSharp.Samples.HistoryData/5.0.3) is used. If Shell inserted the path to this package during the first startup, leave it as is. If you moved the program to another computer, verify the presence of the data there.

The `HistoryData` folder should contain `B/BTCUSDT@BNBFT/2024_03_01` and folders for the following days in March. Select **HistoryData** as the root directory and **Binary** as the data format. Check both parts of the instrument ID, including the venue code after `@`. The sample contains one-minute candles and trades. You do not need a separate file for each candle interval.

![History folder, March date range and binary format](../../../images/shell-sma-history-00.png)

| Parameter | What it sets |
|---|---|
| **History path** | the folder from which the run reads candles and ticks |
| **From**, **To** | boundaries of the backtest period. In the example from March 1 to March 31, the calculation ends at 00:00 UTC on March 31. To include the entire day of March 31, set the upper boundary to April 1 |
| **Storage format** | in what form the history is stored on the disk |
| **Match on touch** | the condition for a limit order execution upon touching its price |
| **Check trading venue status** | enables checking of the trading venue status upon order submission |
| **Delay** | how much model time will pass before processing the order |

## Test the execution model with one order

![Execution model settings for the simulation](../../../images/shell-model-parameters.png)

To verify **Match on touch**, a limit order must already be present in the queue. In the example, the best bid in the order book is 99, and the best ask is 101. A limit buy order of one unit at 100 remains in the queue. One second later, a trade occurs at 100, and another second later, a trade occurs at 99.

| Condition | When a buy order at 100 was executed |
| --- | --- |
| Match on touch enabled | On the first trade, at the limit price |
| Match on touch disabled | On the second trade, when the market price fell below the limit |

If you immediately place a buy order at 101 or 102, it will meet a sell order at 101 and execute at 101 in both modes. This order is convenient for testing two other settings. Change them one at a time.

- In the **Delay** field, set three seconds. In the example, the order is sent at 00:00:00 UTC. The next event in the history arrives five seconds later. The execution in **Own trades** has a time of 00:00:03 UTC. The delay is measured by simulation time.
- Enable **Check trading state**. If the Level 1 data reports a trading halt for the instrument before order submission, the emulator rejects the order. Open **Orders** and check the rejection reason. This test requires historical data that includes instrument status messages.

## Run

Click the green Start button. On the **Chart** tab, find the intersection of moving averages and compare it with the trade marker. The execution price may differ from the candle price at which the signal was generated.

![Candles and fills around the moving average crossovers](../../../images/shell-backtest-chart-00.png)

For a long-term moving average, 80 closed candles are required. At a 15-minute interval, this amounts to 20 hours of continuous history. The first candles appear before the long-term moving average is ready. If there are no trades throughout the entire period, verify the dates, trading venue code, root folder, and data storage format.

## How to verify profit

For reconciliation, take the results of closed trades at a single point in time, add revaluation of the open position, and subtract commission once. In the Shell with the combined panel **Statistics · P/L**, the table and curve are displayed side by side.

In this run, **16,254.20 + 245.70 − 161.07 = 16,338.83**. With initial capital of 10 million, the return rounds to 0.16%. Looking at closed trades alone leaves out the open position. To examine one line, clear the other checkboxes in the legend.

![Net profit and the final point on the same panel](../../../images/shell-backtest-statistics-00.png)

In the build from the first video lesson with `StockSharp.Studio.Controls.ViewModels 5.0.8`, **Statistics** and **P&L** open in separate tabs. The green line shows the result of closed trades after commission, **16,254.20 − 161.07 = 16,093.13**. A separate series shows the change in value of the open position. Compare legend values for the same date, especially if the final position is nonzero.

![SMA profit and loss curve](../../../images/shell-sma-curve-00.png)

## How to check a fill

In **Orders**, find the required operation by time and number. Compare the volume with the remainder. One order may be filled in several trades.

![First market order with volume, balance and status](../../../images/shell-sma-orders-00.png)

In **Own trades** find the same order number. Compare the actual price and volume of each trade with the markings on the chart.

![First fills on March 2 and 3 with their order numbers](../../../images/shell-sma-trades-00.png)

On March 2 at 06:45 the robot sold one unit at 62,209.40. On March 3 at 06:30 it bought two units at 62,083.90. One closed the short position and the other opened a long position. Before commission the closed portion earned **(62,209.40 − 62,083.90) × 1 = 125.50**. The zero on the market order row is not the fill price.

## How to check the commission

For the built-in SMA strategy, the method `BuiltInStrategies.TryGetCommissionPerTrade` sets a commission of 4.13 per trade. In the **Commissions** section of the emulator settings, the number of **additional** rules is specified. For 39 trades without additional rules, a commission of 39 × 4.13 = 161.07 was charged.

1. Click the pencil in the **Commissions** row. Select **Trade**, click **+**, and select the new row.
2. Set an absolute commission of 1 and a zero minimum. For the **Trade** rule, one fill with a volume of 2 is counted once. For volume-proportional calculations, there is a separate type **Trade (volume)**.
3. Click **OK** and run the test for the same month. Compare the number of fills, then the **Commission** line on the **Statistics** tab.

![Fixed commission of one unit per fill](../../../images/shell-sma-commission-00.png)

The trade count stayed at 39. The commission rose to **39 × (4.13 + 1) = 200.07**. Restore the original settings before the next exercise.

## How to check the risk rule

For SMA with volume 1, the first fill opens a position of one unit. To reverse from a short to a long position, a purchase of two units is required. This example allows you to verify the volume limit of **one order**.

1. After the control test, open **Settings → Risks**. In the lower list, select **Order volume** and click **+**.
2. Set the volume to 2 and the action **Stop trading**. A zero value disables volume checking. A positive threshold includes the boundary itself.

![Stop trading for orders of two units or more](../../../images/shell-risk-limit-00.png)

3. Repeat the test with original settings for March. In our backtest, the first sell order was filled. For subsequent buy attempts of two units in the **Status** column, **Error** appeared.

![Filled sell order and rejected reversal orders](../../../images/shell-risk-orders-00.png)

4. Compare **Own trades**, **Position**, and [the log](log.md). Instead of 39 fills, only one sale and 38 warnings remain. The position remains equal to −1. The selected action did not close the position by itself.
5. To return to the initial conditions, select the added rule and click the red cross to the right of the plus sign. Run the backtest again.

## Compare two trading robots

Click **+** again and select **StairsTrend**. If only one row is visible, drag the lower boundary of the table downward. For each robot separately, verify the instrument, volume, candle interval, dates, commissions, and risk rules. Run the rows sequentially to match the results.

![Two separate runs with their own counters](../../../images/shell-two-runs-00.png)

Save the results of each backtest. Then run both strategies simultaneously. Switch between their rows to view the charts and **Own trades**. With identical initial data, the executed trades of each robot must match its separate backtest results.

![SMA and StairsTrend results in the same workspace](../../../images/shell-simultaneous-check.png)

| Strategy | Number of trades | Final position | Result including commission |
| --- | ---: | ---: | ---: |
| SMA with periods 80 and 30 | 39 | −1 | 16,338.83 |
| StairsTrend with a sequence length of 3 | 203 | −1 | −2,591.89 |

In two concurrent backtests on March history, the time, direction, price, and volume of each trade matched the results of individual backtests. Upon repetition, compare these fields, even if the final counters coincide.

The portfolio name is the same in both rows, `backtest`. Each robot in this example has its own initial balance of 10,000,000. The final balances cannot be summed as results on a single account.

## Generate a signal from an index

Select **SMA Index**. In the **Index expression** field, enter `BTCUSDT@BNBFT + TONUSDT@BNBFT`. For this example, historical data for both contracts must be present in the same folder and cover the same dates.

![SMA Index settings with the sum of two prices](../../../images/shell-index-00.png)

Averages are calculated based on the sum of prices. When a signal is detected, the robot submits separate orders for each component of the index. In **Own trades**, verify the order codes, timestamps, directions, and order numbers. In the provided test, there were 94 fills, two per each of 47 signals. In cases of partial execution, the number of rows per signal may vary.

![Two sales at the same time with distinct order numbers](../../../images/shell-index-fills-00.png)

Updates for two instruments may arrive at different minutes. For example, on March 2, 2024, at 08:02 UTC, price data was available for BTCUSDT, while no record existed for TONUSDT during that minute. During manual verification, do not substitute zero for missing data. For the 80th candle of the index, the open time was 08:15 UTC, the last value arrived at 08:16, and the strategy processed the candle at 08:17. Match signals with processing times and separately verify fills for each contract.

If candles are pressed against the upper edge of the chart, uncheck the **Trade** flag in the legend. The prices of two contracts differ significantly, and the trade markers participate in the calculation of the overall scale. The fill table will remain.

![Index candles and two moving averages](../../../images/shell-index-scale-00.png)

## See also

[Optimization](optimization.md)

[Real-time](real_time.md)
