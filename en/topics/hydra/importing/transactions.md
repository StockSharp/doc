# Transactions

To import your transactions, you need to select **Import \=\> Own Transactions** from the main application menu.

![hydra import executions](../../../images/hydra-import-executions.png)

## The process of importing your transactions

1. Execute **CSV Import Settings**.

   See [Candles](candles.md) import.
2. Configure import parameters for [S#](../../api.md) fields.

   See [Candles](candles.md) import.
3. To preview the data, click the **Preview** button
4. Click the **Import** button.

## Match an order to its fill

Map the order price and quantity separately from the trade price and quantity. In this example, three rows share an order number. Only the second row contains a fill. Canceling the remainder changes the transaction ID. To find the total bought, add the quantities for distinct trade IDs.

![Order registration, partial fill and cancellation of the remainder](../../../images/hydra-import-execution.png)

To verify [position](../working_with_data/view_and_export/positions.md), select the same portfolio, instrument, and date. An empty current value means it was not passed in this row. A explicit zero means the position became zero.
