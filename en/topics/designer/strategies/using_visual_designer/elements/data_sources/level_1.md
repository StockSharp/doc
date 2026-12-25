# Level 1

![Designer Level 1 00](../../../../../../images/designer-level-1-00.png)

This block is used to receive **Level1** data for an instrument.

### Incoming Sockets

- **Instrument** – the instrument for which **Level1** data needs to be received.

### Outgoing Sockets

- **Change** – **Level1** values of the tracked parameter.

### Parameters

- **Value** – the **Level1** parameter that needs to be tracked.
- **Subscribe on Signal** – subscribe to data only after a trigger arrives.

## Two sides of the quote

Select the best buy and best sell from two sources for one instrument. Pass updates to [Synchronization](../common/sync.md). Calculate the spread between sell and buy only after receiving the pair. Before the first buy, a sell price does not yet define the spread.

![Checking the best bid and ask before calculating the spread](../../../../../../images/designer-level-one-spread.png)

## See Also

[Ticks](ticks.md)
