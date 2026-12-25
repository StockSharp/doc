# Interface

Open the trading copy of the strategy in the **Live** folder. On the **Live** ribbon tab, select **Portfolio** and **Security**. Click **Start** to run the strategy and **Stop** to end the run.

![The trading copy in Designer](../../../images/designer-interface-live-trade-00.png)

The strategy tab shows its chart, orders, trades, positions, and statistics. Open additional panels from the **Components** group. See [Live trading settings](../user_interface/components/live_settings.md).

When you add a strategy to **Live**, Designer copies the original [diagram](../strategies/using_visual_designer.md) or [code](../strategies/using_code.md). Edit the original in the **Backtest** folder. When you start the trading copy after changing the original, Designer asks whether to update it.

![Prompt to update the trading copy](../../../images/designer-interface-live-trade-01.png)

- **Yes** applies the source changes and starts the updated copy.
- **No** starts the saved trading copy.
- **Cancel** leaves the strategy stopped.

## Connect and start a strategy instance

Check the connection status separately from the strategy status in the [Strategies Panel](strategies_dashboard.md). After selecting the portfolio and instrument, run only the required line. Ensure that the chart for this specific document updates. To stop, select the same line and wait for completion. The program may remain connected after stopping the strategy instance.

## See also

[Connection settings](../connections_settings.md)
