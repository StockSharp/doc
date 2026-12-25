# Logical Condition

![Designer The logical condition 00](../../../../../../images/designer-logical-condition-00.png)

This element is used to compute a logical formula with two arguments.

## Incoming Sockets

- **Flag** – the flag value (characterizes the state and has two values: raised (true) and lowered (false)).
- **Flag** – the flag value (characterizes the state and has two values: raised (true) and lowered (false)).

## Outgoing Sockets

- **Flag** – the flag value (characterizes the state and has two values: raised (true) and lowered (false)).

## Parameters

- **Operator** - a predefined set of logical formulas AND, OR, Exclusive OR.

## Checking two conditions

Connect a signal to one input and the result of checking the [current position](../positions/current.md) to the other. **AND** requires both values to be true. If a value has yet to arrive, use the debugger to see whether the second input received an event. An unused extra socket imposes no additional condition.

## See Also

[Formula](formula.md)
