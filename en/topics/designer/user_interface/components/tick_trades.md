# Tick trades

The **Trades feed** component displays the individual trades received through the strategy's subscriptions. The strategy determines which instruments to subscribe to.

![Designer Tape Trades](../../../../images/designer-tape-trades.png)

## How to distinguish your trade from a market trade

Compare the **Trades feed** with the **Trades** table. In the first, look for market events by instrument. In the second, find strategy fills and their association with order numbers. To verify the feed, ensure that the strategy is subscribed to ticks. A subscription to the order book provides updates on order changes at price levels, but by itself does not populate the tick feed.

![A fill with the associated order number](../../../../images/designer-own-execution.png)
