# Break points

To add a breakpoint, select the cube and click the ![Designer Debug 01](../../../../images/designer-debug-01.png)**Add Breakpoint** button. The breakpoints are highlighted with a red circle:

![Designer Stopping point 00](../../../../images/designer-debug-break-points-00.png)

When the breakpoint actuates on an element, its background changes to light red.
The element is automatically selected, and the **Element parameters** panel displays its properties and the values of the input and output parameters.
If you point over the input or output parameter with the mouse, a prompt appears with the parameter value.

![Designer Stopping point 01](../../../../images/designer-debug-break-points-01.png)

Breakpoints can be added both before the launch of the testing process and during the testing of the strategy on history.

If you click the ![Designer Debug 01](../../../../images/designer-debug-01.png)**Breakpoints** button, a window will appear in which all breakpoints will be displayed. For each of them, an additional triggering condition can be set. For example, you can set the **True** value for the logical signal. In this case, the breakpoint will stop only if the signal value is **True**.

![Designer Stopping point 02](../../../../images/designer-stopping-point-02.png)

## Break at an output socket

Right-click the small output socket on the right of the **Candles** block. Add a breakpoint and check the block name and output name in the list. A red marker shows the breakpoint. During the backtest, the highlighted block shows the current step.

![Candle output before both averages process it](../../../../images/designer-candle-output-breakpoint.png)

For a numeric output, open the point's properties and set the boundaries. Identical minimum and maximum values allow waiting for a single value. These boundaries define the debugger's stopping condition. The parameters of the block are changed separately.

## Stop at a specific socket

Right-click the input or output socket you want to inspect. This lets you distinguish the moment the block receives its input from the moment it sends the result. Run to the breakpoint, then choose **Continue** to wait for the next event. Right-click the same socket again to remove just that breakpoint. The other markers should remain in place.

## Recommended content

[Step by step execution](step_by_step_execution.md)
