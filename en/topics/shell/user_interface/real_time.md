# Real-time

The **Real-time** tab manages the strategies launched in trading.

![Shell realtime 00](../../../images/shell-real-time-00.png)

To run live, [configure the connection](../connections_settings.md) and connect to the venue first.

Click the gear icon in the strategy row at the top. Its parameters and risk rules appear at the lower left. The tabs on the right show the chart, statistics, profit and loss, orders, fills and monitoring data.

## First run on a demo account

1. Make sure that futures are selected and the **Demo** mode is enabled for the Binance connection. In the [general area](common.md), verify that data from the exchange has arrived.
2. Click **+**, select **SMA strategy** and confirm the selection. Enter `BTCUSDT@BNBFT`. Click the magnifying glass in the **Portfolio** cell and select the demo account. The exchange name in the search only filters the list. Operation mode is set in connection settings.
3. Check the volume, step, and limits for this specific contract. In the example, the volume is `0.003`, the interval is 15 minutes, and the periods for moving averages are 80 and 30. Before starting, verify the position and active orders.
4. Click the green triangle. Check the startup message and wait for candles to appear. Portfolio data on screenshots is hidden.

![SMA running on a demo account with candles loaded](../../../images/shell-live-start-00.png)

A signal may not appear during a short run. In our example, candles arrived, but order and trade counters remained zero. When operations are present, verify them on the strategy's selected tabs and in the [general area](common.md).

Click the red square and check the stop message. The chart will remain on the screen. Check the remaining position and active orders. If trading with the exchange has ended, click **Disconnect** separately.

![Strategy stopped while the connection stays active](../../../images/shell-live-stop-00.png)

## Buttons

| Button | What it does |
|---|---|
| **Refresh** | reads the list of strategies again |
| **Add** | opens the strategy selection window |
| **Remove** | removes the selected strategy from the area |
| **Start** | starts the selected strategy in trading |
| **Stop** | stops it |

## Strategies table

Each row is one strategy. The columns show its state and result:

| Column | What it shows |
|---|---|
| **State** | Strategy state and start/stop buttons for this row |
| **Action** | Gear opens the settings of this instance |
| **Online** | whether the strategy receives real-time data |
| **Trading** | the trading mode of the strategy |
| **Name** | the name set when it was added |
| **Portfolio**, **Security** | what it trades on |
| **Position** | the current position |
| **Order count**, **Number of trades** | how many orders have been placed and how many trades have been executed |
| **P&L change**, **P&L (chart)** | profit and loss and their dynamics |
| **Realized profit**, **Unrealized profit** | the closed and the open part of the result |
| **Error** | the last error of the strategy, if there was one |

## Adding a strategy

Click the green **+** on the top panel. In the **Templates** window, select a ready-made strategy or code template. The **Import** button allows you to add a [diagram from Designer](../run_strategies_from_designer.md). Assign a clear name to the instance and click **OK**.

![Shell templates with C# and Strategy.cs selected](../../../images/shell-code-templates.png)

### How to distinguish two copies of SMA

First, perform a check in simulation mode. Add the **SMA strategy** twice. In the second row, click the gear icon and change the short period from 30 to 20. Open the gear icon in the first row and verify that the period remains 30. It is difficult to distinguish between copies with identical tab names. It is better to assign them different names from the start.

![Two SMA instances and settings for the first row](../../../images/shell-instance-settings.png)

To start one instance, click the green triangle to the left of its row. Click the red square next to it to stop this instance. Check the status of the second row. If the connection is active, verify **Orders** and **Positions** in the [shared area](common.md). Stopping a strategy does not by itself confirm that the position has been closed and all orders have been canceled. After reconnection, wait for fresh data for the same portfolio.

## How to set the schedule

In the strategy parameters, select **Working time** and click the ellipsis button. The scheduler in **Real-time** uses UTC. Allow for the difference between UTC and local time.

1. Set the end date of the period in the first list and click **Add**. Select the created period.
2. Under the adjacent list, specify the start and end of the interval and click **Add** under the time fields. In the example, a regular day lasts from 09:00:00 to 17:59:59.
3. For the shortened Monday, select **Monday** and add it to the list of special days in the period. Click on the new row and in the adjacent column add a specific time from 10:00:00 to 15:59:59. The right group allows setting an exception for a specific date.
4. Click **OK**. To verify, reopen the window, select a period, then Monday. Before selecting the row, the list of intervals is empty.

![Regular hours with a separate Monday interval](../../../images/shell-schedule-00.png)

The scheduler checks the time every 30 seconds. Automatic startup is possible during the first minute of the interval. If Shell is opened at 09:05 while the interval starts at 09:00, this minute has already passed. Outside of the working interval, the scheduler stops a running strategy. Unchecking the flag disables these commands.

## See also

[Common](common.md)

[Emulation](emulation.md)
