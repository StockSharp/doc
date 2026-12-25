# Replace an order

![Designer Moving applications 00](../../../../../../images/designer-moving-applications-00.png)

This block is used for modifying an order for an instrument.

### Incoming Sockets

- **Trigger** - the signal that determines when to move an order.
- **Order** - the order that will be modified.
- **Price** - numerical value of the new price.
- **Volume** - numerical value of the new volume.

### Outgoing Sockets

- **Order** - the modified order, which can be used to obtain transactions for it using the **Transactions by Order** element and for display on the chart using the **Chart Panel** block.
- **Error** - an error in moving the order.
- **Trade** - the trade for the placed order.

Parameters

- **Zero Price** – a zero price registers a market order.

## Change the price and remaining quantity

In the palette find **Order replacing**. Submit the original active order and a new price. First, pause before sending and check the remaining quantity. After receiving the response, compare the state of the old order with the parameters of the new order. If the original order has already been fully filled before the command is received, there is no further action to take.

In a separate scenario, set a new volume of 2 and a price of 330. Verify the order number and the actual price of your own trade. Support for changing one transaction depends on connection and section.

![Original order and new limit price in the diagram](../../../../../../images/designer-replace-order.png)

## See Also

[Cancel Order](cancel.md)
