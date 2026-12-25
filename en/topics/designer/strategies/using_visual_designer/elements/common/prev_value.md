# Prev value

![Designer The previous value 00](../../../../../../images/designer-previous-value-00.png)

The cube is used to obtain the previous value passed to the input, with the specified offset.

## Incoming sockets

- **Any data** - a certain type of data received and passed.

## Outgoing sockets

- **Any data** - a certain type of data received and passed, entered at the input with the offset specified in the parameters.

## Parameters

- **Data type** - the data type that can be entered through the input socket. If you change this parameter, the data type for the parameters is automatically changed.
- **Offset** - the size of the offset, the output value for how many changes will lag behind the input one.

## Shift by one candle

Set the type to **Candles** and a shift of 1. After the first completed candle, return nothing. On the second candle, compare the exit time with the exit time of the first candle. On the third candle, compare the exit time with the exit time of the second candle. If a signal is required only after several events, use [delay](delay_value.md).

![Candle series connected to the previous value and signal delay blocks](../../../../../../images/designer-previous-candle.png)

## Recommended content

[Random](random.md)
