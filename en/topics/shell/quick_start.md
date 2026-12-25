# Quick start

Launch the installed application or [build Shell from source code](installing_shell.md). For the first backtest, local history and a strategy from the distribution are sufficient.

## Main window

At the top of the window, switch between tabs [General](user_interface/common.md), [Real-time](user_interface/real_time.md), and [Simulation](user_interface/emulation.md). At the bottom, open [Logs](user_interface/log.md) to check strategy messages.

![Strategy list, selected instance settings and results pane](../../images/shell-run-workspace.png)

Everything Shell writes — connection settings, the window layout, the list of strategies, imported Designer schemes and the local quote storage — is located in the `Data` folder next to the executable file.

## Run a strategy on historical data

1. Open **Emulation** and click the green **+** on the top panel.
2. Select **SMA strategy** and click **OK**. Each selection adds a separate instance.

![Shell templates with C# and Strategy.cs selected](../../images/shell-code-templates.png)

3. Click the gear in the new strategy row. In the **Settings** panel, open **Parameters**. Check the instrument, `backtest` portfolio, volume, candle interval and moving average periods.
4. On the **History** tab, specify the period, folder, and format for saved data. Return to the strategy line and click the green triangle on the left.
5. Wait for the calculation to complete. On the right, open **Own trades** and verify the first operation with the label on the chart. If the list is empty, check [history availability](user_interface/emulation.md).

To try your own logic, [choose a code template and start the debugger](create_strategy.md).

## Connection

Go to the connection settings and select the required connector. How to set up a connection is described in the [Connections settings](connections_settings.md) section.

Then click **Connect**. The connection state is displayed in the status bar and next to the button.

After connecting, the portfolios, securities, orders and own trades received from the connection appear on the [Common](user_interface/common.md) tab.

![Shell common tab after connecting](../../images/shell-common-00.png)

## Strategy in trading

Go to the [Real-time](user_interface/real_time.md) tab.

For the first run, use the demo account. Add a strategy via **+**, select the instrument and portfolio for this specific connection. Verify open orders and position. Run only the required line. The shutdown procedure and account reconciliation are described in the [Real-time](user_interface/real_time.md) section.

## See also

[Common](user_interface/common.md)

[Real-time](user_interface/real_time.md)

[Emulation](user_interface/emulation.md)
