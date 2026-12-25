# Any market data types

[Hydra](../../hydra.md) allows you to use alternative data types to obtain various kinds of market data.

This is necessary if the source does not allow downloading the required market data. So, for example, several types of market data can be used at once to build the **Order book**.

IMPORTANT\! **Order book** can be built from the **Order Log** or **Level 1**, provided that these data types contain the best prices.

**Level 1** gives an order book of the best prices only — one row for buying and one for selling. An order book for the whole selected depth is built from the **Order Log**: it contains every placed, cancelled and executed order.

Remember that **Level 1** values can be downloaded from any source that provides real-time market data. **Level 1** can also be received by [converting](../tasks/converter.md) from the **Order book**.

To build it, you need to:

1. Select the period and instrument for which you want to get market data.![Hydra panel for building an order book from the order log](../../../images/hydra-level-1-build-depth-data.png)
2. Select the **Build from** field and select the required data type![hydra type build data](../../../images/hydra-type-build-data.png)

   IMPORTANT\! If **Order Book, Order Log, Level 1** are selected as a source for building a candle, a selection of additional parameters appears.![hydra ext proper build data](../../../images/hydra-ext-proper-build-data.png)
3. After setting the parameters, click the ![hydra candles](../../../images/hydra-candles.png) button.![Hydra result of building an order book from the order log](../../../images/hydra-level-1-build-depth-data-result.png)

To build **Candles**, the option of building candles of a larger Time Frame from candles of a smaller Time Frame is also available. 

For example, if there are candles with a Time Frame of 1 minute, you can build candles with a Time Frame of 5 minutes from them by selecting the appropriate type in the **Build from** line.

**Watch [video tutorial](../videos/building_order_books.md)**

## Why does the order book depth differ?

Compare one moment for three **Build from** options. Saved levels are shown in the snapshots. When building only from best prices, Level 1 displays the best bid and best ask. When building from order log, the result depends on the sequence of order registrations, fills, and cancellations.

After changing the source, press **Find** again. Match the best offer before the order execution and after it. If there is no volume at this level, the best price should become the next available price. For verification, save the snapshot time and the method of construction.
