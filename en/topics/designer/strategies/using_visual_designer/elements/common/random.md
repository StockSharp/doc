# Random Value

![Designer Random 00](../../../../../../images/designer-random-00.png)

This block is used to generate a random value.

## Incoming Sockets

- **Trigger** - the signal (any value except `False`) that determines the moment when you need to pass a generated random value through the outgoing socket.

## Outgoing Sockets

- **Value** - a random value.

## Parameters

- **Min** - the minimum permissible value boundary.
- **Max** - the maximum permissible value boundary.

![Designer Random 01](../../../../../../images/designer-random-01.png)

## Test both branches with deterministic inputs

Connect the output to the comparison `> 2`. Set both boundaries to 2. Verify the false result. Then set the range from 3 to 4 to verify the true branch. Only after that expand the range on both sides of the threshold. Results of individual runs may differ. For profitability verification, use reproducible input data.

![Lower and upper bounds of the random number generator](../../../../../../images/designer-random-bounds.png)

## See Also

[Change in P/L](pnl_strategy.md)
