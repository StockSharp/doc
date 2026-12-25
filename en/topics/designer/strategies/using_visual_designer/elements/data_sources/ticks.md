# Ticks

![Designer Ticks](../../../../../../images/designer-ticks-00.png)

This block is used to receive **Tick** data for an instrument.

### Incoming Sockets

- **Security** – instrument for which ticks need to be received.

### Outgoing Sockets

- **Tick** – a tick transaction.

### Parameters

- **Subscribe on Signal** – subscribe to data only after a trigger arrives.

## Maximum volume within a minute

Connect the tick stream to an element that remembers the maximum volume of the current minute. When the minute changes, restart the count from zero. In the tutorial example, two trades with a volume of 105 are encountered. When selecting only strictly greater volumes, only the price of the first trade remains. If equality is allowed, the second event will replace the price. Details see in [strategy example](../../../../videos/strategy_max_volume.md).

![Selected tick price at the custom block output](../../../../../../images/designer-largest-tick.png)

## See Also

[Index](index.md)
