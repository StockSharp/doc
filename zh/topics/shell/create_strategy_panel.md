# 创建策略面板

[Shell](../shell.md) 中的每个策略都有两个面板：[模拟](user_interface/emulation.md)区域中的设置面板和[实盘](user_interface/real_time.md)区域中的监控面板。默认情况下，这两个面板都是通用面板：参数表，以及模拟时的历史数据设置选项卡。当策略除此之外还有其他内容需要展示时，才需要自定义面板。

## 模板

面板位于 `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`。自定义面板是一个普通的 Avalonia `UserControl`，其中使用两个通用面板之一：

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="我的策略，测试" />
</UserControl>
```

`TestingView` 是设置面板，`MonitoringView` 是监控面板。`Header` 属性是面板在其标题栏中显示的名称。

面板的数据上下文始终是 `StrategyDraftViewModel`，也就是用户正在编辑的模型。通过它可以访问策略名称、参数、运行设置和当前状态，因此自定义元素可以直接绑定到该模型，而无需访问主窗口。

## 将面板绑定到策略

哪个策略显示哪个面板由 `StrategyDraftViewLocator` 决定。其中列出了“区域 + 模板类型 → 面板”的对应关系：

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// 在此处理其他模板类型。
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

最后两行就是默认面板：没有添加任何对应关系的策略会使用这两个面板。

## 自动更新计数器

对于[突破策略](create_strategy.md)，在通用的`Backtest`之前添加一个单独的选项。验证两个模型属性，以确保该面板仅用于此模板的仿真。

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

在网格的第一行，将文本块连接到 `Name` 和 `Performance.Trades`。在第二行放置 `TestingView`。停止后，将计数与**交易数量**列进行比较。计算过程中更新可能在不同时间到达。点击常规SMA旁边的齿轮。参数上方没有额外行。返回策略并点击其旁边的齿轮。计数器再次显示该实例的结果。

![Range Breakout 和 SMA 的独立结果](../../images/shell-breakout-repeat.png)

通过 [DesktopDriver](../mcp/desktop_driver.md) 验证时，将 `AutomationProperties.AutomationId="LessonTrades"` 分配给一个文本块。使用 `ui_find` 查找该元素，在 `ui_snapshot` 的响应中读取 `state.text.value`。将其数值与 `ui_grid_rows` 中指定行的 `TradesCount` 进行比对，停止后即可验证。对于在启动前新创建的实例，该值为零。

## 显示K线和移动平均线

一个策略类可以实现 `IShellStrategyChartSource`。`PrepareChart` 方法接收来自 Shell 的图表。通过 `AddCandles()` 向一个K线区域添加K线，通过 `AddIndicator(average)` 添加平均值。

在K线处理器中，将数据形成并以单次调用发送到图表中。使用K线和指标点相同的时间。

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

启动时，重置指标的状态。在 `ReleaseChart` 中，释放对元素和图表的引用。在示例中，移动平均线仅用于显示。在示例中，对 BTCUSDT 3 月历史数据以 15 分钟间隔进行分析，SMA(20) 的第一个值为 61,310.105。将前 20 个收盘价相加并除以 20。该点对应于 UTC 时间 04:45 3 月 1 日的 K线，其值在 K线收盘后才能确定。

重启**同一实例**。在图例中应仍保留一个K线系列和一条线。两次计算均生成了2,879根K线、2,860个平均值和564次成交。交易执行验证确认了每次操作的时间、方向、价格和成交量均匹配。

![同一区域内的K线和橙色 SMA 20](../../images/shell-custom-chart-00.png)

## 无需显示的内容

无需在自己的面板中绘制成交图表、统计信息、收益曲线、订单和自有成交：它们是旁边的独立面板，对任何策略都会自动填充内容。

## 推荐内容

[创建策略](create_strategy.md)
