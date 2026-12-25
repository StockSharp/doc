# Drawing Order Book

A strategy from code can draw data on the [Order Book](../../../user_interface/components/order_book.md) panel similarly to the [Order Book](../../using_visual_designer/elements/market_depths/order_book_panel.md) cube. For this, the following code needs to be written.

1. Create a descendant of the [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource) interface, which **Designer** uses to identify the source. In the example case, the [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource) class is used, which is the default implementation of the interface:

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. Override the [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources) property:

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

Thus, the strategy will indicate to external code (in this case, the [Order Book](../../../user_interface/components/order_book.md) panel) which sources of order books are available. The multitude of sources occurs in the case when the strategy works with several order books (different instruments, or order books with various modifications, such as, for example, [thinned order book](../../using_visual_designer/elements/market_depths/sparse_order_book.md)).

3. Initialize the market depth subscription in `OnStarted2(DateTime time)`. The example draws snapshots that contain price levels. The last book with quotes remains visible after the backtest.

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

In the Do handler, a call is made to the [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)) method, which sends the order book for drawing.

4. Open the [Order Book](../../../user_interface/components/order_book.md) panel and select `Book from C#` in the source list.

  ![Designer_Source_Code_OrderBook_00](../../../../../images/designer-source-code-order-book-00.png)

5. After launching the strategy for testing, the order book will be filled with data:

  ![Designer_Source_Code_OrderBook_01](../../../../../images/designer-source-code-order-book-01.png)

## Verify the subscription and the chart

Subscribe to the order book of the selected instrument. In the handler, pass the same subscription, the panel source, and the obtained snapshot to `DrawOrderBook`. In the graphical component, select the corresponding source name. Set a breakpoint in the handler and compare the first levels with the table after resuming.

In the tutorial history on April 1, 2025, there were 828 screenshots. Check the short and full startup, then repeat the test. One subscription should not turn into multiple handlers after a restart.

![Order book update handler in the strategy code](../../../../../images/designer-depth-handler.png)
