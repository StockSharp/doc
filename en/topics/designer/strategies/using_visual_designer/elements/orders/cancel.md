# Order Cancellation

![Designer Cancellations 00](../../../../../../images/designer-cancellations-00.png)

This block is used to cancel an order for an instrument.

### Incoming Sockets

- **Trigger** – the event that triggers the order cancellation.
- **Order** – the signal used to determine the moment when an order needs to be canceled.

### Outgoing Sockets

- **Order** – the canceled order, which can be used to retrieve transactions for it using the **Transactions** element, as well as to display it on the chart using the **Chart Panel** block.
- **Error** – an error in cancelling the order (for example, the order has already been executed or canceled earlier).

## How to cancel only one of two orders

On input **Order** pass an object from the output of the first [registration](register.md), and on trigger — the event for cancellation. During pause, compare sequence numbers, prices, and remaining quantities of both orders. Repeat with the second registration. For already inactive orders, a new cancellation is not sent. In this case, do not wait for the second confirmation of cancellation.

![Canceling one order by its link to the registration block](../../../../../../images/designer-cancel-one.png)

## See Also

[Mass Orders Cancel](mass_cancel.md)
