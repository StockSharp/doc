# Position

![Designer Position 00](../../../../../../images/designer-position-00.png)

The element is used to obtain information on the position change for the specified instrument and portfolio.

### Incoming sockets

- **Instrument** - the instrument for which you want to obtain a position.
- **Portfolio** - the portfolio for which you want to obtain a position.

### Outgoing sockets

- **Position** - the numeric value of the position on the instrument or the current amount of available funds on the account. This value is generated when either the position or the funds change and after the strategy is started.

### Parameters

- **Money** - when the flag on the input is set, the element only accepts the portfolio, the money position for the selected portfolio is passed to the output of the element.

## Re-entry signal with an open position

Compare the current position with zero and combine the result with the entry signal using a [logical condition](../common/logical_condition.md) **AND**. Once a purchase has been executed, the second signal will not pass. Until the first execution, the position may remain zero. For this interval, additionally monitor the status of the active order.

![AND condition requiring a signal and a flat position](../../../../../../images/designer-entry-gate.png)

## Recommended content

[Protect Position](protect.md)
