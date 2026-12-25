# 创建自定义模块

与[通过策略图创建模块](../../using_visual_designer/composite_elements.md)类似，也可以使用 C# 代码创建自定义模块。代码模块的功能比策略图模块更灵活。

要通过代码创建模块，请在 **自己的元素** 文件夹中创建该模块：

![Designer 源代码元素 00](../../../../../images/designer-source-code-elem-00.png)

下面的示例模块继承自 [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement) 类，代码如下：

```cs
/// <summary>
/// 示例图表元素演示输入和输出插槽的用法。
/// 
/// https://doc.stocksharp.com/topics/Designer_Combine_Source_code_and_standard_elements.html
/// </summary>
public class EmptyDiagramElement : DiagramExternalElement
{
	private readonly DiagramElementParam<int> _minValue;

	public EmptyDiagramElement()
	{
		// 演示如何创建参数的示例属性

		_minValue = AddParam("MinValue", 10)
			.SetBasic(true) // 使参数在基本模式中可见
			.SetDisplay("参数", "最小值", "最小值参数说明", 10);
	}

	// 输出插槽是带 DiagramExternal 特性的事件

	[DiagramExternal]
	public event Action<Unit> Output1;

	[DiagramExternal]
	public event Action<Unit> Output2;

	// 输入插槽是带 DiagramExternal 特性的方法参数

	// 取消注释后，每次收到新参数都会调用 Process 方法
	// （无需等待获取所有输入参数）
	//public override bool WaitAllInput => false;

	[DiagramExternal]
	public void Process(CandleMessage candle, Unit diff)
	{
		var res = candle.ClosePrice + diff;

		if (diff >= _minValue.Value)
			Output1?.Invoke(res);
		else
			Output2?.Invoke(res);
	}

	public override void Start()
	{
		base.Start();

		// 启动前添加逻辑
	}

	public override void Stop()
	{
		base.Stop();

		// 停止后添加逻辑
	}

	public override void Reset()
	{
		base.Reset();

		// 添加重置内部状态的逻辑
	}
}
```

在这段代码中，模块包含两个输入端口和两个输出端口。对方法应用 [DiagramExternalAttribute](xref:StockSharp.Diagram.DiagramExternalAttribute) 特性，即可定义输入端口：

```cs
[DiagramExternal]
public void Process(CandleMessage candle, Unit diff)
```

对事件应用该特性即可定义输出端口。示例模块包含以下两个事件：


```cs
[DiagramExternal]
public event Action<Unit> Output1;

[DiagramExternal]
public event Action<Unit> Output2;
```

因此，模块也会包含两个输出端口。

示例还演示了如何为模块创建属性：

```cs
_minValue = AddParam("MinValue", 10)
	.SetBasic(true) // 使参数在基本模式中可见
	.SetDisplay("参数", "最小值", "最小值参数说明", 10);
```

使用 [DiagramElementParam](xref:StockSharp.Diagram.DiagramElementParam`1) 类后，系统会自动处理设置的保存和恢复。

**最小值** 属性被标记为基本属性，因此会显示在[基本属性](../../using_visual_designer/diagram_panel.md)模式中。

已注释的 [WaitAllInput](xref:StockSharp.Diagram.DiagramExternalElement.WaitAllInput) 属性控制何时根据输入端口的数据调用方法：

```cs
//public override bool WaitAllInput => false;
```

取消注释后，只要至少有一个值到达，**进程** 方法就会立即被调用。在本例中，该值可以是K线或数值。

要将创建的模块添加到策略图，请在组件面板的 **自己的元素** 部分选择该模块：

![Designer 源代码元素 01](../../../../../images/designer-source-code-elem-01.png)

> [!WARNING]
> 使用 C# 代码创建的模块不能用于同样使用 C# 代码创建的策略，只能用于通过[模块](../../using_visual_designer.md)创建的策略。

## 测试一个模块的两个输出

复制示例并将其命名为 `Split`。为每个实例添加一个 `Limit` 参数。将K线作为输入。计算收盘价与开盘价的绝对差值。如果结果大于或等于阈值，则将其传递到第一个输出；否则，将其传递到第二个输出。

1. 编译模块。从 **自己的元素** 中将其移动到流程图中两次。将两个输入连接到同一组五分钟K线源。
2. 将上方模块的阈值设为 0.20，下方模块的阈值设为 0.30。在上方模块的第一个输出端口和下方模块的第二个输出端口设置断点。两个断点的最小值和最大值都设为 0.20。
3. 运行回测。示例使用 2021 年 12 月 2 日 Sberbank 股票的一分钟历史数据。当 K线实体大小为 0.20 时，上方模块会触发。点击 **继续**。调试器将在同一根 K线上暂停在第二个模块的下方输出端口。

![同一K线序列连接两个 Split 模块，第二个输出在阈值 0.30 处暂停](../../../../../images/designer-split-two-limits.png)

将下方模块的阈值改为 0.20 并重复测试。数值相等时会触发第一个输出。此时调试器不会再在第二个输出处暂停。

## 另请参阅

[创建指标](create_own_indicator.md)
