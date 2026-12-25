# Create strategy

## Write a strategy in Shell

This section applies to builds with the built-in editor. If the **Templates** window lists only SMA, SMA Index and two Stairs strategies, [add a class to the source code](#shell-strategy-source). In that build, **Create** adds a template description.

Open **Emulation**, click **+** and choose the C#, F# or Python template. Open **Code** in the strategy settings. Edit the template and choose an instrument with historical data to try your idea on past prices.

![Strategy source in the Code tab of the simulator](../../images/shell-code-editor.png)

For the first check, select **C#**, set the instrument and history, open **Code**, and press **F5**. If instead of stopping, a compiler message appears, find the line number and position in the parentheses. For example, if the compiler expects a semicolon, check the end of the previous expression. Correct the text and restart. To ensure the strategy receives candles, set a breakpoint in the handler.

### Inspect a condition on each candle

1. In the C# template, find `OnCandle`. Put the caret on the `LogInfo` line and press **F9**. The template has already assigned `close` and `size` by that point.
2. Click in the editor and press **F5**. When execution pauses, inspect **Locals**. Expand `candle` to see its fields. The yellow line is the next statement to run.

![Local variables just before the strategy logs a candle](../../images/shell-debug-locals-00.png)

Select `close` and press **Ctrl+Alt+Q**. Add two more expressions to **Watch**, pressing **Enter** after each one.

- `close > candle.OpenPrice` tells you whether the candle closed above its opening price.
- `close * size` multiplies the closing price by the order size.

Press **F5** again. At the next stop the debugger reevaluates each expression and highlights changes. Here the close moved from 61,287.40 to 61,792.20.

![Updated price and expression values on the next candle](../../images/shell-debug-watch-00.png)

To edit a watch, select its row and press **F2**. For example, change `candle` to `candle.ClosePrice` and press **Enter**. Use **→** and **←** to expand and collapse object fields or collection items.

To stop only on up candles, press **Shift+F9** on the breakpoint line and enter `close > candle.OpenPrice`. Press **F5** to continue. Set the condition after the assignment to `close` so the variable is in scope.

![Breakpoint condition and two watched expressions](../../images/shell-editor-condition.png)

In the BTCUSDT example with fifteen-minute candles for March 1, 2024, set the condition after the second pause. The 00:15 UTC candle closed at 61,792.20. The next three candles closed below their opening prices. Press **F5** to skip them and stop at the 01:15 UTC candle, which closed at 61,580.00. If the debugger stops every time, check the expression and click **Apply**.

**F10** steps over a call, **F11** steps into it and **Shift+F11** returns to the caller. **Shift+F5** ends debugging. To compare the result with individual fills, open the [backtest results](user_interface/emulation.md).

[Check a moving average signal in Designer](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## Add a strategy to the Shell source tree

The strategies included in [Shell](../shell.md) are located in `Shell.Avalonia/Shell.Core/Strategies/`. Your own strategy is added there as well and goes through three steps: the strategy class, an entry in the catalog and, if needed, its own panel.

## Strategy class

A strategy is a regular descendant of `Strategy` from StockSharp. There is nothing Shell-specific in it:

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "My strategy";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// The group is taken from the resources so that the parameter goes to the same group as the standard ones.
			.SetDisplay("Length", "Moving average length", LocalizedStrings.Parameters)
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

		// data subscriptions and trading logic
	}
}
```

The entry point is `OnStarted2(DateTime)`, not `OnStarted`: by the time it is called, the strategy has already received the instrument, the portfolio and the connection, so you can subscribe to data right here.

A parameter declared with `Param(...)` and a specified `SetOptimize(...)` automatically appears on the [Optimization](user_interface/optimization.md) tab: the list of iterated parameters and the iteration bounds are read from the strategy itself rather than set separately.

## Strategy catalog

For the strategy to appear in the selection window, it has to be added in two places.

The first is the factory in `BuiltInStrategies`, which creates an instance by the type identifier:

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

Add a description to the `_all` list of the `BuiltInStrategyTemplates` class. Declare the constant `MyTypeId` there as well and refer to it in the factory as `BuiltInStrategyTemplates.MyTypeId`.

```cs
new StrategyTemplateDefinition(MyTypeId, "My strategy", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "Length", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` returns the instrument, portfolio, volume, and candle series. For each additional parameter, specify the key, label, type, initial value, required flag, minimum, and maximum.

For general purposes, `StrategyTemplateKinds.Generic` is suitable. Built-in strategies have values `Sma`, `SmaIndex`, `StairsTrend`, `StairsCountertrend`. Diagrams imported from Designer have the form `Designer`.

`StrategyMaterializer` applies the values from the **Parameters** tab to the strategy instance. Add the parsing logic for new parameters there.

The strategy settings are saved and restored by the shell: you do not need to write separate saving code.

### Test a range breakout

In the sample `RangeBreakoutStrategy`, on a closed candle, the closing price is compared with the boundaries of the **previous** candle. First, save the previous boundaries in local variables. Then update the maximum and minimum fields with the values from the current candle. The first observation only establishes the boundaries.

In the templates catalog, the example has identifier `RangeBreakout` and name **Range Breakout**. In `StrategyMaterializer.ApplyBuiltInParameters`, assign to the `Series` property the value `GetSeries(draft)`. Otherwise, changing another series in the interface may not affect the strategy subscription.

![Range Breakout in the strategy templates](../../images/shell-breakout-00.png)

After rebuilding, select the new row in **Emulation**. The March 2024 test on fifteen-minute `BTCUSDT@BNBFT` candles produced 564 trades. To verify the result, compare the times, prices and quantities of the first buy and the next sell.

## Own panel

If the standard parameter panel is enough, nothing needs to be done — Shell shows it by itself. An own panel is needed when the strategy has something to show beyond its parameters: how to set it up and how to monitor it is described in the [Create strategy panel](create_strategy_panel.md) section.

## See also

[Create strategy panel](create_strategy_panel.md)

[Run strategies from Designer](run_strategies_from_designer.md)
