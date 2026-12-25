# 绘制订单簿

代码策略可以在[订单簿](../../../user_interface/components/order_book.md)面板中绘制数据，效果与[市场深度面板](../../using_visual_designer/elements/market_depths/order_book_panel.md)模块相同。为此，需要编写以下代码。

1. 创建 [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource) 接口的实现，**Designer** 使用该接口识别数据源。本例使用 [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource) 类，即该接口的默认实现：

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. 重写 [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources) 属性：

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

这样，策略便会向外部代码（本例中为[订单簿](../../../user_interface/components/order_book.md)面板）说明可用的订单簿数据源。如果策略使用多个订单簿，例如不同交易品种的订单簿，或经过不同方式处理的订单簿（如[稀疏订单簿](../../using_visual_designer/elements/market_depths/sparse_order_book.md)），则可以提供多个数据源。

3. 在 `OnStarted2(DateTime time)` 中初始化市场深度订阅。示例只绘制包含价格档位的快照，因此回测结束后仍会显示最后一份有报价的订单簿。

```cs
var bookSubscription = new Subscription(DataType.MarketDepth, Security);

bookSubscription
	.WhenOrderBookReceived(this)
	.Do(book =>
	{
		if (!book.IsFullEmpty())
			DrawOrderBook(bookSubscription, _bookSource, book);
	})
	.Apply(this);

Subscribe(bookSubscription);
```

在 Do 处理程序中调用 [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)) 方法，将订单簿发送到界面进行绘制。

4. 打开[订单簿](../../../user_interface/components/order_book.md)面板，在数据源列表中选择 `Book from C#`。

  ![Designer 源代码订单簿 00](../../../../../images/designer-source-code-order-book-00.png)

5. 启动策略测试后，订单簿中会显示数据：

  ![Designer 源代码订单簿 01](../../../../../images/designer-source-code-order-book-01.png)

## 验证订阅和图表

订阅所选交易品种的订单簿。在处理程序中，传递相同的订阅、面板源以及获取到的快照到 `DrawOrderBook`。在图形组件中选择相应的源名称。在处理程序中设置断点，并在恢复执行后将第一层级与表格进行对比。

在2025年4月1日的教程历史记录中，共有828张截图。请检查启动的简要和完整流程，然后重复测试。重启后，一个订阅不应转换为多个处理器。

![策略代码中的订单簿更新处理程序](../../../../../images/designer-depth-handler.png)
