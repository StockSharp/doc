# Brute-force

To switch to strategy optimization mode, on the **Backtest** tab open the **Open** drop-down list and select **Optimization**. The optimization example will be considered using the SMA strategy created [from cubes](../strategies/using_visual_designer/first_strategy.md).

![Designer Optimization 00](../../../images/designer-optimization-00.png)

A tab named Optimization + 'Strategy Name' will open in the workspace. The **Optimization** tab is divided into two areas: on the left — what and how to optimize, on the right — the optimization result:

![Designer Optimization 02](../../../images/designer-optimization-02.png)

- At the top left is **Mode**: **Brute Force** or **Genetic**. Below it are the tabs: **Parameters** — the strategy parameters, which are [iterated over](optimization_parameters.md); **Genetic** — settings for [genetics](genetic.md); **Settings** — settings of the emulation and of the optimizer itself, for example how many runs to execute simultaneously (**Parallel**) and how many iterations are allowed (**Iterations**).
- On the right is **Progress**: how much time has elapsed, approximately how much is left, and how many iterations have been completed out of those planned. Below it are the **Table** tab, each row of which is the result of testing the strategy with unique parameters, and the **Chart** tab for displaying the results in the form of a [3D chart](3d_chart.md).

The example tests two values for each of the two SMA periods. The progress panel shows the completed iterations and the estimated time remaining. The results table contains one row per combination.

![Designer Optimization 03](../../../images/designer-optimization-03.png)

## Parameter table and panel buttons

In the parameters table, each row shows how many values it produces given the specified **From**, **To**, and **Step** (column **Count**), and what is wrong with the row (column **Error**) — for example, a zero step. Below the table, it shows how many backtests the full parameter combination will generate and the first error, if any.

The **Start**, **Stop** and **Reset** buttons are located right on the optimizer panel, and below them is the progress bar of the current run. The results table has a **Security** column: the instrument the run was made on.

![Designer Optimization 04](../../../images/designer-optimization-04.png)

## Checking nine combinations

Enable fast and slow moving average periods. Set values to 5, 10, 15 and 20, 25, 30 respectively. This results in 3 × 3 = 9 pairs. Leave all other parameters, instrument, and history unchanged.

After completion, sort the table by net profit. Repeat one row as a regular backtest. For `SBER@MICEX` on April 1, 2025, with periods 15 and 30, a purchase was made at 305.28. The final price of 305.64 with a position of +1 yields 0.36. The maximum of 0.51 relates to another moment.

![Profit curves for combinations of two periods](../../../images/designer-optimization-results.png)

## See also

[Example of backtesting](../backtesting/getting_started.md)
