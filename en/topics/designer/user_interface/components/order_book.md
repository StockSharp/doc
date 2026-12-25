# Order book

The **Order book** component is a table of limit orders for the purchase and sale. At the top of the component, you should select the data source from which the data will be received. The source of the data is the [Order book panel](../../strategies/using_visual_designer/elements/market_depths/order_book_panel.md) cube. 

In the strategy, you can use several different types of order books (or from different instruments) simultaneously, and display them in different panels. 

![Designer Panel Market Depth](../../../../images/designer-panel-market-depth.png)

The screenshot shows the `Raw book` source in a backtest on BTCUSDT history. The selector also offers the grouped book and the book with missing price levels filled in for the same strategy.

## How to match the order book with a trade

First, check the code and the trading venue. To execute a buy order, find the best sell order before the trade and the first snapshot after it. Match the times with milliseconds. The snapshot shows remaining orders at each level. The volume of the executed trade can be found in [the feed](tick_trades.md), and your own fill can be verified in [strategy trades](trades.md).

## Recommended content

[Positions](positions.md)
