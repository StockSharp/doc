# Get current position

This scheme calculates the order volume for reversing a position.

![Designer Determination of the volume position 00](../../../../../images/designer-determination-of-volume-position-00.png)

The [Position](../elements/positions/current.md) cube reads the position for the instrument and portfolio selected in the strategy when both inputs are left unconnected. Connect its output to the `pos` input of both **Formula** cubes.

Use `pos + 1` with **Validation** set to `pos == 0`. This branch returns a starting size of 1 when the position is empty. Use `abs(pos) * 2` with **Validation** set to `pos != 0` to get the volume needed to reverse an open position.

Connect the two formula outputs to **Combination** and set its type to **Numeric value**. Only the branch whose validation passes produces a value.

## Filled position and active orders

Match the **Current Position** with fills for the same instrument and portfolio. If registration is delayed or if an order is partially filled, separately calculate the remaining unfilled order amount. A zero position prior to the first trade does not guarantee that a new entry order can be reissued.

## Recommended content

[Get order book price level](get_order_book_price_level.md)
