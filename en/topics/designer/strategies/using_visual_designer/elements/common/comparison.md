# Comparison

![Designer Comparison 00](../../../../../../images/designer-comparison-00.png)

An element is used to compare two input objects.

## Incoming sockets

- **Value 1** – values that can be compared (for example, a numeric value, a string, an indicator value, etc.).
- **Value 2** – values that can be compared (for example, a numeric value, a string, an indicator value, etc.).

## Outgoing sockets

- **Flag** – the flag value (indicates the state and has two values: up (true) and down (false)).

## Parameters

- **Left** – the parameter whose value will be used on the left side of the comparison.
- **Operator** – the condition by which you need to compare the passed values.
- **Right** – the parameter whose value will be used on the right side of the comparison.

When you change the operator, the cube name automatically changes to the operator name.

## State and transition

To check whether the first moving average is above the second, select `>`. The result can stay true for several candles. [Crossover](crossing.md) detects a change in their relative order. Set breakpoints on both outputs and compare how often each fires. A missing event and a false value have different meanings.

## Recommended content

[Indicator](indicator.md)
