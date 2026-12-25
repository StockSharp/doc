# Index

![Designer Index 00](../../../../../../images/designer-index-00.png)

The cube is used to create your own index. 

### Outgoing sockets

- **Security** - the calculated index, represented as a **Security**.

### Parameters

- **Index** - the mathematical formula of a combination of several instruments (for example, (AAPL@NASDAQ+10)\*(abs(20\/GOOG@NYSE)).
- **Ignore errors** - the set flag indicates that errors will be ignored when calculating the index.
- **Calculate extended information** - the set flag indicates that in calculating the index, in addition to the basic information (Total volume, Opening price, Closing price, Highest price, Lowest price), the extended information (Total trade turnover, Opening volume, Closing volume, Maximum volume , Minimum volume) will be calculated.

Available mathematical formulas are similar to the cube [Formula](../common/formula.md).

## Two prices and one index

For `SBER@MICEX` and `GAZP@TQBR`, take five-minute candles from the same time period. Subtract twice the closing price of GAZP from the closing price of SBER. Manually verify the first two points. The index calculation itself does not send orders.

To [verify two positions](../../../../videos/pair_trading.md) in the simulator, use synchronized quotes. If one source updates later, check whether both prices fall within the same [synchronization window](../common/sync.md).

![Two synchronized sources and the branches of a pairs strategy](../../../../../../images/designer-pair-index.png)

## Recommended content

[Variable](variable.md)
