# Get order book price level

This scheme reads the price of the fifth bid level.

![Designer Event model 00](../../../../../images/designer-event-model-00.png)

Connect the output of [Order book](../elements/market_depths/order_book.md) to a [Converter](../elements/converters/converter.md) set to **Market depth**.

Open **Property**, type `Bids[4].Price`, and click **Apply**. Indices start at 0, so index 4 selects the fifth bid. Use `Bids[4].Volume` for its volume. When the fifth level is absent, the converter emits no value.

## Check the result when the order book has too few levels

Insert [Truncated order book](../elements/market_depths/truncated_order_book.md) with a depth of 3 before the converter. Compare the breakpoints at the converter’s input and output. Order book snapshots keep arriving even though they lack a fifth level. Leave the missing price unset instead of substituting zero.

## Recommended content

[Gallery](../../../strategy_gallery.md)
