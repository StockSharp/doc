# Crossing

Place the first line on **Up**, the second on **Down**. The block tracks the change in order of two comparable values. On output, the **Flag** event appears only upon a transition.

| On the previous comparison | Now | Event |
|---|---|---|
| First below second | First greater than or equal to second | True |
| First greater than or equal to second | First less than second | False |
| First is below second | First remains below | No event |
| First is greater than or equal to second | First remains greater than or equal to | No event |

If the first line approached from below and matched the second one, the transition upward has already occurred. Further growth does not create a new event. When moving from above, to achieve a transition downward, it is necessary to drop strictly below. To check the position on each update, use [Comparison](comparison.md).

![Moving average series connected to the crossover inputs](../../../../../../images/designer-crossing-inputs.png)

See also [Creating a Composite Element](../../composite_elements.md) and [Value Delay](delay_value.md).
