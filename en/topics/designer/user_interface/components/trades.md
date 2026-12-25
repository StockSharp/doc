# Trades

The **Trades** component is a table with trades, which displays complete information about all trades of the strategy:

![Designer The transaction 00](../../../../images/designer-trades-00.png)

To verify a single operation, find the order number in the [orders](orders.md) table, then locate its fill in the trades. Compare the time, direction, price, and volume. If there are multiple fills, account for each one. Verify the result against the [position](positions.md) change. The order price and the trade execution price may differ.

## Multiple fills for one order

Select the rows with the same order number and add up the quantities. In this example, three fills account for 0.612 of an immediate sell order for 0.615. Only the remaining 0.003 is canceled. To calculate the average fill price across several prices, multiply each price by its filled quantity, add the products and divide by the total filled quantity.

![One sell order filled at several prices](../../../../images/designer-partial-fills.png)

## Recommended content

[P&L equity](pnl_equity.md)
