# Combination

![Designer Association 00](../../../../../../images/designer-association-00.png)

The cube is used to combine the same type of data coming from different cubes into one output parameter for passing to another element or to divide the received data into several elements.

## Incoming sockets

- **Any data** - specifies the type of data received and passed.

## Outgoing sockets

- **Any data** - specifies the type of data received and passed.

## Parameters

- **Type** - specifies the type of data received and passed.

## When are different inputs needed?

For the general flow, set the type **Indicator value** and connect both averages to a single input. Each incoming value will generate a separate event. If you need to compare two lines, pass them to separate inputs [Comparison](comparison.md). If values need to be aligned by time, use [Synchronization](sync.md).

## Recommended content

[Comparison](comparison.md)
