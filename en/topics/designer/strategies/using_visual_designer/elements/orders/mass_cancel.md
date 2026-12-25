# Mass Order Cancellations

![Designer Mass Cancellations 00](../../../../../../images/designer-mass-cancellations-00.png)

This block is used for canceling all orders for an instrument.

### Incoming Sockets

- **Trigger** - the signal that determines the moment when it's necessary to cancel orders.
- **Portfolio** – the portfolio for which all orders need to be canceled.
- **Security** – the instrument for which all orders need to be canceled.

### Outgoing Sockets

- **Result** - a flag signaling the success of the operation.

### Parameters

- **Direction** – the direction of the orders being canceled (buy or sell), acts as a cancellation signal for the order.

## Check filtering by order side

Create active buy and sell orders from one strategy in the emulator. Select only buy orders. Until the strategy stops, compare the states of both rows. The sell order must remain active. Verify your orders within the selected instruments and portfolio.

Repeat the request to cancel sell orders while two buy orders are active. The request can succeed even if no orders match. Compare the order table before and after the request to see how many orders were canceled. If cancellation is rejected, the response indicates failure.

![Filtering a group of orders by side before cancellation](../../../../../../images/designer-cancel-side.png)

## See Also

[Order Registration](register.md)
