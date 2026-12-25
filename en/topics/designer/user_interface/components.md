# Components

The program window and strategy document have their own panels. For example, the **Logs** panel on the **Common** tab displays application messages, while the **Trades** panel on the **Backtest** tab relates to the selected strategy. Before moving a panel, check the header of its group. For information on how to fix it to a desired edge, see [Work Area](workspace.md).

During testing or trading, there arises a need to fully control the process. For complete control and analysis, [Designer](../../designer.md) includes graphical components that can be added by selecting them in the **Ribbon** under the **Components** group:

![Designer Components](../../../images/designer-components.png)

- [Chart](components/chart.md) - represents a candlestick chart and/or indicators. Contains all the [Chart Panel](../strategies/using_visual_designer/elements/common/chart.md) cubes present in the strategy.
- [P/L](components/pnl_equity.md) - represents a chart of Profit/Loss (unrealized), Profit/Loss (realized), and commissions.
- [Trades](components/trades.md) - represents a table with trades, displaying complete information about all the strategy's trades.
- [Orders](components/orders.md) - represents a table with orders, displaying complete information about all the strategy's orders.
- [Positions](components/positions.md) - represents a table of positions for the strategy's instruments.
- [Statistics](components/statistics.md) - represents a table, grouped by categories: P/L, Trades, Positions, Orders. It contains data about the strategy's performance.
- [Trade Tape](components/tick_trades.md) - represents a table with trades, displaying complete information about all the trades for selected instruments.
- [Position Chart](components/positions.md) - represents a Position chart.
- Properties - represents a table of [Testing Properties](components/backtesting_settings.md) or a table of [Live Trading Properties](components/live_settings.md).
- [Scheme](../strategies/using_visual_designer/diagram_panel.md) - represents the schema designer.
- [Source Code](../strategies/using_code.md) - represents a window for creating or editing strategies based on source code.
- [DLL](../strategies/using_dll/dll_panel.md) - a window for viewing DLL metadata. In case of creating a strategy based on a ready DLL.
- [Options Position Chart](../strategies/using_visual_designer/elements/options/chart_positions.md) - represents an options position chart.
- [Options Board](../strategies/using_visual_designer/elements/options/option_desk.md) - represents an options table.
- [Depth](components/order_book.md) - represents a table of limit orders for buying and selling.
- [Order Log](../../terminal/user_interface/components/order_log.md) - represents a table with orders, displaying complete information about all orders for selected instruments.
