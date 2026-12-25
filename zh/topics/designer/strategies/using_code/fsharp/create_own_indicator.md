# 创建指标

## F# 中的价格变动

创建一个名为 `WindowChange` 的 **F#** 指标。保留最近 N 个收盘价，并将窗口中的第一个价格从最后一个价格中减去。将该指标连接到已完成的K线，并在价格下跌时进行测试。结果可以为负数，而 [价格范围](../csharp/create_own_indicator.md) 始终为零或正数。

在控制记录 `SBER@MICEX` 的第3个周期中，前几个值为0.10、0.11和−0.04。在UTC时间10:20的第5个周期，值为0.06。重新启动计算并验证之前指标的历史数据是否已被清除。

![用 F# 计算窗口末值与首值之差](../../../../../images/designer-window-change.png)

有关在 [API](../../../../api.md) 中创建自定义指标的方法，请参阅[自定义指标](../../../../api/indicators/custom_indicator.md)。此类指标与 **Designer** 完全兼容。

要创建指标，请在 **策略图** 面板中选择 **指标** 文件夹，右键单击该文件夹，然后在上下文菜单中选择 **添加**：

![Designer 源代码指标 00](../../../../../images/designer-source-code-indicator-00.png)

指标代码如下：

```fsharp
/// <summary>
/// 演示如何保存和加载参数的示例指标。
/// 将输入价格改变 +20% 或 -20%。
///
/// 更多示例：
/// https://github.com/StockSharp/StockSharp/tree/master/Algo/Indicators
///
/// 文档：
/// https://doc.stocksharp.com/topics/designer/strategies/using_code/fsharp/create_own_indicator.html
/// </summary>
type EmptyIndicator() as this =
	inherit BaseIndicator()

	// 内部字段
	let mutable changeValue = 20
	let mutable counter = 0
	let mutable isFormedValue = false

	/// <summary>
	/// 用于调整输入价格的百分比值（+/-）。
	/// </summary>
	member this.Change
		with get () = changeValue
		and set value =
			changeValue <- value
			this.Reset()

	/// <summary>
	/// 指示指标是否已形成（已可用于交易）。
	/// </summary>
	override this.CalcIsFormed() = isFormedValue

	/// <summary>
	/// 将指标重置为初始状态。
	/// </summary>
	override this.Reset() =
		base.Reset()
		isFormedValue <- false
		counter <- 0

	/// <summary>
	/// 处理输入值的主要逻辑。
	/// </summary>
	override this.OnProcess(input: IIndicatorValue) : IIndicatorValue =
		// 每第 10 次调用尝试返回“空”值
		if RandomGen.GetInt(0, 10) = 0 then
			// 空值仍只包含时间，不包含实际数据
			DecimalIndicatorValue(this, input.Time)
		else
			// 每次调用时递增计数器
			counter <- counter + 1

			// 收到 5 个输入后，指标视为已形成
			if counter = 5 then
				isFormedValue <- true

			let mutable value = input.ToDecimal()

			// 按 +/- Change% 随机改变
			let randomFactor = decimal (RandomGen.GetInt(-changeValue, changeValue)) / 100m
			value <- value + (value * randomFactor)

	// 返回最终指标值
			let result = DecimalIndicatorValue(this, value, input.Time)
			// 随机将其标记为最终值或非最终值
			result.IsFinal <- RandomGen.GetBool()
			result

	/// <summary>
	/// 从指定的 <see cref="SettingsStorage"/> 加载指标设置。
	/// </summary>
	override this.Load(storage: SettingsStorage) =
		base.Load(storage)
		this.Change <- storage.GetValue<int>(nameof(this.Change))

	/// <summary>
	/// 将指标设置保存到指定的 <see cref="SettingsStorage"/>。
	/// </summary>
	override this.Save(storage: SettingsStorage) =
		base.Save(storage)
		storage.SetValue(nameof(this.Change), this.Change)

	/// <summary>
	/// 包含当前 <see cref="Change"/> 值的字符串表示。
	/// </summary>
	override this.ToString() =
		sprintf "变化: %d" this.Change

```

该指标接收输入值，并根据 **变化** 参数对该值进行随机偏移。

有关指标方法的说明，请参阅[自定义指标](../../../../api/indicators/custom_indicator.md)。

要将创建的指标添加到策略图，请使用 [指标](../../using_visual_designer/elements/common/indicator.md) 模块，并在其中选择所需指标：

![Designer 源代码指标 01](../../../../../images/designer-source-code-indicator-01.png)

属性面板会显示此前在指标代码中定义的 **变化** 参数。

> [!WARNING]
> 使用 F# 代码创建的指标不能用于同样使用 F# 代码创建的策略，只能用于通过[模块](../../using_visual_designer.md)创建的策略。
