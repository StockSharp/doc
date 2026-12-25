# Optimization

The **Optimization** tab selects the strategy parameters by iteration: it runs the same strategy on the same history as many times as there are combinations of parameters, and shows the result of each run.

![Shell optimization tab](../../../images/shell-optimization-00.png)

Optimization is available only in the [Emulation](emulation.md) area. [Real-time](real_time.md) does not have this tab: there is nothing to iterate parameters with on a live connection.

## What to iterate

The parameter table lists the parameters of the selected strategy that can be iterated. A parameter takes part in the iteration only when it is checked; for a checked one, the start, the end and the step are set. What exactly can be entered depends on the parameter type: an integer has integer values, a boolean has only two values.

The iteration bounds are set to the right of the buttons:

| Field | What it sets |
|---|---|
| **Runs** | the maximum number of runs to make; 0 means no limit |
| **Batch** | how many runs to execute at the same time |

The number of combinations is recalculated as the parameters are checked, so you can see in advance what the iteration will amount to.

## Iteration progress

The **Optimization** button starts the iteration, and **Cancel** stops it. The status line says what is happening: the iteration is being planned, so many runs are being executed, the iteration has stopped after so many runs, the iteration has not produced a single run. The bar next to it shows how much has been passed.

## Result

The result is shown in three ways at the same time:

- a table where each row is one run with its parameter values, final profit and equity curve;
- a surface over two selected parameters;
- the same surface as a heat map.

Selecting a row in the table shows the equity curve of that run.

## How to distinguish a completed backtest from an interrupted one

For quick verification, set the long moving average to 80. Mark only the short one, and set the range from 10 to 40 with a step of 10. This will result in four combinations. Set **Batch** to 1 so the values are checked sequentially. Changing the batch size does not affect the number of combinations.

Stop the backtest during the second pass. Next to the table, it is visible how many variants have been fully calculated. In this example, one out of four calculations has been completed.

![Short moving average period from 10 to 40 in steps of 10](../../../images/shell-optimization-stop-settings.png)

On the **Results** tab, the first variant shows 100% in the **Progress** column, while the second is stuck at 14%. The percentage depends on the moment when **Undo** is pressed. The row for the second variant displays results only for the portion of history already processed.

![First run complete and second run interrupted](../../../images/shell-optimization-interrupted.png)

Repeat the run over the same [emulation period](emulation.md) without interrupting it. With a short moving average of 20 candles, maximum profit was 5,423.12 at the time of interruption. It reached 17,269.92 in the full run. Net profit at the end of that run was 10,340.55.

Compare the same metric across completed runs. Of the four variants, period 30 produced the highest net profit, 16,338.83.

## How to compare two moving averages

Open [SMA example on Binance history](emulation.md). For parameter selection, specify **From** and **To** as March 1 and March 16, 2024. For separate verification, leave March 17–31. Remove the additional commission rule from the previous exercise.

| Parameter | From | To | Step | Values |
|---|---:|---:|---:|---:|
| Long MA | 40 | 120 | 20 | 5 |
| Short MA | 10 | 30 | 10 | 3 |

1. Mark only these two lines. When the short moving average is below 40, the pair 40 and 40 will be included. There are no intersections between two identical lines. Therefore, limit the short moving average to 30.
2. Ensure that the number of iterations under the table is specified as **15**. Leave the **Runs** field at 0, and set the **Batch** field to 1 for sequential execution.
3. Click **Optimization**. Wait for all backtests to complete.

![SMA parameter ranges and completed optimization runs](../../../images/shell-sma-search-00.png)

Scroll the table to the right, sort the **Net profit** column in descending order, and highlight the first row. Return to the beginning of the table to read the periods. The **Max profit** column shows the maximum value during the backtest. Based on this, you can determine an alternative order.

Open **Chart** and select the same metric **Net profit** for the Z-axis. Go to **Heatmap**. In the bottom row, find columns 80 and 60. Each cell corresponds to one pair of parameters.

![Net profit by long and short moving average periods](../../../images/shell-sma-heatmap-00.png)

## Test on another date range

Fix both scenarios until new results are viewed. Move **To** to March 31, then **From** to March 17. For the long moving average, set limits at 60 and 80 with a step of 20. For the short moving average, specify 30 in both fields. This will result in two backtests. Compare the rows by parameter values, as the order may change.

![Two validation runs with the same short period](../../../images/shell-sma-validation-00.png)

| Long / Short | Net profit at selection | Net profit at validation | Max drawdown at validation |
|---|---:|---:|---:|
| 80 / 30 | 7 282,60 | 8 963,50 | 5 686,60 |
| 60 / 30 | 6 980,00 | 4 243,80 | 7 559,00 |

These are the values from the table of specific Shell backtests. Only one period changed, so in this version the surface has no second axis and the thermal map may remain empty. See the **Results** tab.

Each run starts recalculating averages from scratch and without carrying over positions from the previous run. It is not possible to sum two totals to obtain the result of a continuous March backtest. In this exercise, the entire month has already been seen in the first lesson on emulation. For independent verification of a new strategy, predefine a period whose results have not yet been examined.

## See also

[Emulation](emulation.md)
