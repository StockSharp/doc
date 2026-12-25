# Orders

The **Orders** component is a table with orders, which displays complete information about all the orders of the strategy. 

The list above the table selects which orders to show: **All**, only active ones (**Active**), executed ones (**Done**) or rejected ones (**Failed**).

![Designer Applications 00](../../../../images/designer-applications-00.png)

How to copy table rows, search and filter them, and configure columns is described in the [Working with tables](../../../terminal/user_interface/tables.md) section.

## Partial fill

A sell order for 0.615 has 0.017 left after the first fill of 0.598. Compare the remaining quantity with the original quantity minus the sum of [fills for this order](trades.md). If you cancel the remainder, the status can be **Canceled** while the [position](positions.md) is still open.

## Recommended content

[Trades](trades.md)
