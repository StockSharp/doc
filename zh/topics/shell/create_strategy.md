# 创建策略

## 在 Shell 中编写策略

本节适用于带内置编辑器的版本。如果 **模板** 窗口中只有 SMA、SMA Index 和两种 Stairs 策略，请[在源代码中添加类](#shell-strategy-source)。在该版本中，**创建** 按钮用于添加模板说明。

打开**模拟**，单击 **+** 并选择 C#、F# 或 Python 模板。在策略设置中打开**代码**，修改模板并选择有历史数据的品种。

![模拟器代码选项卡中的策略源代码](../../images/shell-code-editor.png)

第一次检查时，选择 **C#**，设置交易品种和历史数据，打开 **代码**，按 **F5**。如果程序没有停止，而是出现编译提示，找到提示中的行号和括号位置。例如，如果编译器期望一个分号，检查前一个表达式的末尾。修正文本后重新启动。为了确保策略能够接收到K线，应在处理函数中设置断点。

### 逐根 K 线检查条件

1. 在 C# 模板中找到 `OnCandle`，将光标放在 `LogInfo` 所在行，按 **F9**。此时 `close` 和 `size` 已经赋值。
2. 单击编辑器，按 **F5**。首次暂停时查看局部变量。展开 `candle` 即可查看各字段。黄色行表示下一条将执行的语句。

![记录 K 线日志前的局部变量](../../images/shell-debug-locals-00.png)

选中 `close`，按 **Ctrl+Alt+Q**。再向监视窗口添加以下两个表达式，每次按 **Enter** 确认。

- `close > candle.OpenPrice` 判断收盘价是否高于开盘价。
- `close * size` 计算收盘价与委托数量的乘积。

再次按 **F5**。下次暂停时，调试器会重新计算表达式并突出显示变动的值。示例中的收盘价从 61,287.40 变为 61,792.20。

![下一根 K 线的价格与表达式结果](../../images/shell-debug-watch-00.png)

选中监视行并按 **F2** 可编辑表达式。例如，将 `candle` 改为 `candle.ClosePrice` 后按 **Enter** 确认。使用 **→** 和 **←** 可以展开或折叠对象字段及集合元素。

如只想在阳线处暂停，请在断点行按 **Shift+F9**，输入 `close > candle.OpenPrice`，再按 **F5** 继续。将断点设在给 `close` 赋值之后，条件才能读取该变量。

![断点条件和两个监视表达式](../../images/shell-editor-condition.png)

在 BTCUSDT 示例中，针对 2024 年 3 月 1 日的十五分钟 K线，设置条件在第二次暂停之后。00:15 UTC 时的 K线收盘价为 61,792.20。接下来的三个 K线均以低于开盘价的价格收盘。按 **F5** 跳过它们，并在 01:15 UTC 的 K线收盘价 61,580.00 处停止。如果调试器每次都会停止，请检查表达式并点击 **应用**。

按 **F10** 单步跳过调用，按 **F11** 进入调用，按 **Shift+F11** 返回调用方，按 **Shift+F5** 结束调试。可在[模拟结果](user_interface/emulation.md)中核对每笔成交。

[在 Designer 中验证移动平均线信号](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## 将策略添加到 Shell 源代码中

[Shell](../shell.md) 自带的策略位于 `Shell.Avalonia/Shell.Core/Strategies/`。自定义策略也添加到这里，需要完成三个步骤：策略类、清单中的条目，以及（如有需要）自定义面板。

## 策略类

策略是 StockSharp 中 `Strategy` 的普通派生类，其中没有任何 Shell 特有的内容：

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "我的策略";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// 分组取自资源，使该参数与标准参数归入同一分组。
			.SetDisplay("长度", "移动平均线的长度", LocalizedStrings.Parameters)
			.SetOptimize(10, 50, 5);
	}

	public int Length
	{
		get => _length.Value;
		set => _length.Value = value;
	}

	protected override void OnStarted2(DateTime time)
	{
		base.OnStarted2(time);

		// 数据订阅和交易逻辑
	}
}
```

入口点是 `OnStarted2(DateTime)` 而不是 `OnStarted`：调用该方法时，策略已经获得交易品种、投资组合和连接，因此可以直接在这里订阅数据。

通过 `Param(...)` 声明并设置了 `SetOptimize(...)` 的参数会自动出现在[优化](user_interface/optimization.md)选项卡上：要遍历的参数列表及遍历范围直接从策略本身读取，无需单独设置。

## 策略清单

要让策略出现在选择窗口中，需要将其添加到两个位置。

第一个位置是 `BuiltInStrategies` 中的工厂，它根据类型标识符创建实例：

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

在 `BuiltInStrategyTemplates` 类的 `_all` 列表中添加描述，并声明常量 `MyTypeId`，并在工厂中将其引用为 `BuiltInStrategyTemplates.MyTypeId`。

```cs
new StrategyTemplateDefinition(MyTypeId, "我的策略", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "长度", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` 返回交易品种、组合、成交量和K线序列。对于每个额外的参数，需指定键、标签、类型、初始值、必填标志、最小值和最大值。

一般情况下，`StrategyTemplateKinds.Generic` 是合适的。内置策略的值为 `Sma`、`SmaIndex`、`StairsTrend`、`StairsCountertrend`。从 Designer 导入的流程图形式为 `Designer`。

用户在**参数**选项卡中设置的值会被应用到 `StrategyMaterializer` 实例中：在那里，也新增了参数解析功能。

策略设置由外壳负责保存和恢复，无需编写单独的保存代码。

### 测试价格区间突破

在教学示例中，`RangeBreakoutStrategy` 在 K线收盘时，将收盘价与 **前一根** K线的高低点比较。先把原来的上下界保存到局部变量中，再用刚收到的 K线的最高价和最低价更新字段。第一根 K线只用于确定初始边界。

在模板目录中，示例的标识符为 `RangeBreakout`，名称为 **Range Breakout**。在 `StrategyMaterializer.ApplyBuiltInParameters` 中，将 `Series` 属性赋值为 `GetSeries(draft)`。否则，界面中更改其他系列可能不会影响策略的订阅。

![策略模板列表中的 Range Breakout](../../images/shell-breakout-00.png)

重建之后，在**模拟**中选择新的行。2024年3月对十五分钟`BTCUSDT@BNBFT` K线进行的测试产生了564笔交易。为验证结果，比较首次买入和下一次卖出的交易时间、价格和数量。

## 自定义面板

如果标准参数面板已经足够，则无需执行任何操作，Shell 会自动显示该面板。当策略除参数外还有其他内容需要展示时，才需要自定义面板：如何设置和监控该面板，请参阅[创建策略面板](create_strategy_panel.md)。

## 推荐内容

[创建策略面板](create_strategy_panel.md)

[运行 Designer 策略](run_strategies_from_designer.md)
