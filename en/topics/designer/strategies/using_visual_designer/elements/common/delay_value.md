# Value Delay

![Designer Delay 00](../../../../../../images/designer-delay-00.png)

This component is used to delay the transmission of a value for a specified number of iterations.

## Input Sockets

- **Trigger** – A signal (any value except `False`) that initializes the internal counter to start the delay countdown.
- **Input** - Any incoming value (except for [unfinished candles](../data_sources/candles.md) or [non-final indicator values](indicator.md)) that decreases the internal counter. When the counter reaches zero, it is deactivated, and the outgoing socket is activated. If the counter was not activated by the **Trigger**, incoming values are ignored.

## Output Sockets

- **Signal** – Outputs a signal when the counter reaches zero, indicating the end of the delay.

## Parameters

- **Duration** - Specifies the delay duration in iterations.

![Designer Delay 01](../../../../../../images/designer-delay-01.png)

## How to count events

In the palette, find **Delay Signal**. Set the trigger to true, and connect the input to completed candles. For a delay of 2, check the second candle. For a delay of 3, check the third candle. After the trigger activates, a persistent true trigger can initiate a new count. In the example with a delay of 2, the next stop occurs on the fourth candle. When the trigger is false, data flows through, but the count does not start.

## See Also

- [Comparison](comparison.md)
