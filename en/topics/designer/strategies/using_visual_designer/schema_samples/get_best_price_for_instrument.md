# Get best price for instrument

This scheme reads the best bid price of the selected instrument.

![Designer Get the best rates for the tool 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

The [Order book](../elements/market_depths/order_book.md) cube receives updates for the instrument selected in the strategy when its instrument input is left unconnected. Connect its order book output to a [Converter](../elements/converters/converter.md).

Set the converter type to **Market depth**. Open **Property**, enter `BestBid.Price`, and click **Apply**. Each update with a bid produces its best bid price.

## Incomplete pair and timeout

Replay a recording in which the first ask arrives without a bid. Set the [synchronization timeout](../elements/common/sync.md) to one second. In the sample, the next update arrives after 23 seconds. It must not complete the expired pair. The next valid quotes are 305.26 and 305.22, giving a spread of 0.04.

## Recommended content

[Get current position](get_current_position.md)
