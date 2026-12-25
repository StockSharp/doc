# Trades by strategy

![Designer The transaction strategy 00](../../../../../../images/designer-trades-strategy-00.png)

The cube is used to obtain all the strategy trades. 

## Incoming sockets

- **Instrument** - the instrument for which you need to obtain trades. If the instrument is not passed, then trades by all strategy instruments are transferred to the output.

## Outgoing sockets

- **Trades** – trades occurring on the specified instrument. They can be displayed using the **Chart panel** element.

## Opening and closing trades

Show the flow on the chart and match order numbers with the **Trades** table. For [position protection](../positions/protect.md), use the exit specifically on the opening order. If all strategy fills are directed toward protection, its own closing trades will return to the input.
