# Truncated order book

![Designer MarketDepthTruncateDiagramElement 00](../../../../../../images/designer-marketdepthtruncatediagramelement-00.png)

The cube is used to obtain an order book truncated to a specified depth.

### Incoming sockets

- **Order book** is an order book that needs to be truncated.

### Outgoing sockets

- **Order book** is the truncated order book.

### Parameters

- **Depth** – the maximum depth of the order book.

## Check the order book depth limit

Leave three levels on each side and pass the result to the [Converter](../converters/converter.md). For a buy order, specify `Bids[2].Price`. In the first screenshot example, the price is 305.21. Selecting `Bids[4].Price` will not generate a signal because the fifth level has been excluded. Similarly, check `Asks[2].Price` on the sell side.

![Limiting the number of order book levels](../../../../../../images/designer-depth-limit.png)

## Recommended content

[IV book](../options/iv_book.md)
