# Create strategy panel

Every strategy in [Shell](../shell.md) has two panels: the setup panel in the [Emulation](user_interface/emulation.md) area and the monitoring panel in the [Real-time](user_interface/real_time.md) area. By default, both are common: the parameter table and, for emulation, a tab with the history settings. An own panel is needed when the strategy has something to show beyond that.

## Blank

The panels are located in `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`. An own panel is a regular Avalonia `UserControl` that uses one of the two common panels inside:

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="My strategy, testing" />
</UserControl>
```

`TestingView` is the setup panel, `MonitoringView` is the monitoring panel. The `Header` property is the caption with which the panel names itself in its title bar.

The data context of the panel is always `StrategyDraftViewModel` — the very model the user edits. It gives access to the strategy name, its parameters, the run settings and the current state, so your own elements are bound to it directly, without accessing the main window.

## Binding the panel to the strategy

Which panel is shown for which strategy is decided by `StrategyDraftViewLocator`. It lists the pairs "area + template kind - panel":

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// Handle the other template types here.
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

The last two lines are the default panels: a strategy for which nothing has been added gets them.

## Update a counter automatically

For the [breakout strategy](create_strategy.md), add a separate option before the general `Backtest`. Verify two model properties to ensure the panel is used exclusively for this template in emulation.

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

In the first row of the grid, attach text blocks to `Name` and `Performance.Trades`. In the second row, place `TestingView`. After stopping, compare the count with the column **Number of trades**. Updates during calculation may arrive at different times. Click the gear next to the regular SMA. There is no additional row above the parameters. Return to the strategy and click its gear. The counter again shows the result of this instance.

![Separate results for Range Breakout and SMA](../../images/shell-breakout-repeat.png)

To verify via [DesktopDriver](../mcp/desktop_driver.md), assign `AutomationProperties.AutomationId="LessonTrades"` to a text block. Find it using `ui_find`. In the response from `ui_snapshot`, read `state.text.value`. Match the number against `TradesCount` in the required row of `ui_grid_rows` after stopping. For a newly created instance before startup, the value is zero.

## Display candles and a moving average

A strategy class may implement `IShellStrategyChartSource`. The `PrepareChart` method receives the chart from Shell. Add a candle to one candle area via `AddCandles()` and an average via `AddIndicator(average)`.

In the candle handler, form the data and send it to the chart in a single call. Use the same time for the candle and indicator point.

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

Reset the indicator when the strategy starts. In `ReleaseChart`, release references to the elements and chart. This example uses the moving average only for display. On the March BTCUSDT history with a 15-minute interval, the first SMA(20) value is 61,310.105. Add the first 20 closing prices and divide by 20. The point belongs to the March 1 candle that starts at 04:45 UTC. Its value becomes available when the candle closes.

Restart the **same instance**. The legend should still show one candle series and one line. Both runs produced 2,879 candles, 2,860 moving average values and 564 fills. Every fill matched by time, side, price and quantity.

![Candles and the orange SMA 20 line in the same pane](../../images/shell-custom-chart-00.png)

## What you do not need to show

You do not need to draw the trades chart, statistics, equity curve, orders and own trades in your panel — these are separate panels next to it, and they are filled by themselves for any strategy.

## Recommended content

[Create strategy](create_strategy.md)
