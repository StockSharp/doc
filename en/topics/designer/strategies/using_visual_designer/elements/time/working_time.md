# Working Time

![Designer Working time 00](../../../../../../images/designer-working-time-00.png)

This block is used to determine the working time for the strategy. For example, to define when trading is taking place for a specific instrument or when the strategy is allowed to trade.
#### Incoming Sockets

- **Any Data** - the block accepts any value but takes the timestamp from it, which is then compared to the block's parameters.
#### Outgoing Sockets

- **Flag** - a flag that determines whether the timestamp meets the block's parameters (true) or not (false).
#### Parameters

- **Time From** - the start time of the working time.
- **Time To** - the end time of the working time.

The block can be used to determine when trading is conducted for multiple instruments from different trading platforms.

![Designer Working time 01](../../../../../../images/designer-working-time-01.png)

## Schedule boundaries

To verify, set **From** to 07:05 and **To** to 07:10 UTC. Compare events at the beginning, at the end, and after the interval. Both boundaries are inclusive. During the break, when no input arrives, there is also no new logical response. Verify this by placing a breakpoint on the source [time](current_time.md).

## See Also

[Is Trading Allowed](trade_allow.md)
