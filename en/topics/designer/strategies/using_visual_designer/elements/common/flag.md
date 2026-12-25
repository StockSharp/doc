# Flag

![Designer Flag](../../../../../../images/designer-flag-00.png)

The "Flag" component is used to manage a binary flag, which can be set or reset based on incoming signals.

## Input Sockets

- **Trigger**: Accepts any value except `False`. Sets the flag upon receiving the first appropriate value. If the flag is already set, subsequent signals are ignored until it is reset.
- **Reset**: Accepts any value except `False`. Resets the flag, allowing it to respond to subsequent triggers.

## Output Sockets

- **Signal**: Outputs a signal when the flag is set.

## How to allow one entry per session

After the first impulse, the flag maintains its state. For the next session, connect a separate reset branch. Set the reset interval in [Working Time](../time/working_time.md). Feed the result directly to **Reset**, and through logical negation to **Trigger**. Within the reset interval, reset is allowed, and initiation is blocked.

Check the block without candles. If the source did not provide an event during reset, the onset of a new day will not change the state. Select the interval containing input events and compare the number of triggers.

![Separate session branch for resetting the flag](../../../../../../images/designer-session-flag.png)
