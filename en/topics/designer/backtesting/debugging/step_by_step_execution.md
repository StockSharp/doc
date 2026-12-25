# Step by step execution

To start step-by-step execution, place a breakpoint on the element where execution should stop first. After [Designer](../../../designer.md) stops on that element, click the ![Designer Debug 03](../../../../images/designer-debug-03.png)**Next element** button. Designer will move from one element to the next and show how the strategy is executed step by step.

To enter a **Composite element**, wait until step-by-step execution reaches it, then click ![Designer Debug 04](../../../../images/designer-debug-04.png)**Step in**. The next step will be executed inside the **Composite element**. To leave the **Composite element**, click ![Designer Debug 05](../../../../images/designer-debug-05.png)**Step out**.

## Check how the diagram branches

Set a breakpoint on the output of the candle source connected to both SMAs. When execution pauses, check which block is highlighted. Step once and watch execution move to the indicator.

![One step from the candle output to SMA 10](../../../../images/designer-step-to-indicator.png)

Keep stepping until you see the second branch run. Receiving a candle does not necessarily mean the indicator is ready. For example, an SMA 80 needs 80 values for a complete window.

## Check the evaluation order

At a breakpoint, write down both prices and the comparison result. Advance one step and check which input received the result. The next time you reach the breakpoint, compare the candle timestamp with the previous one. Several steps can process the same candle.

## Recommended content

[Optimization](../../optimization/brute_force.md)
