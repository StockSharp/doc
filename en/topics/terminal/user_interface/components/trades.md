# Trades

The Terminal trades component displays executed strategy trades and their details. The shared component guide below describes the trades table.

See 

[Trades](../../../designer/user_interface/components/trades.md)

## How to link fills with an order

In the orders table, find the number of the desired operation and the remaining amount. For your own trades, select the same portfolio and instrument. Find all fills for one order and compare their numbers. Two different trades may have the same time down to the millisecond.

In the reversal example, one sell order of 0.006 is filled in two parts: 0.0012 and 0.0048. Both lines are needed to calculate the position. When multiple prices are involved, the average execution price is obtained by dividing the sum of the products of prices and volumes by the total volume. Verify the result against [the position](positions.md).
