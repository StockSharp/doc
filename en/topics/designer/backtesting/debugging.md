# Debugging

For C#, F# and Python strategies, see [debugging source code](../strategies/using_code/editor.md). The steps below cover visual strategies.

In the process of strategy testing, it often becomes necessary to check what data enters the input of a given cube or is passed at its output. To do that, the [Designer](../../designer.md) features the **Debugger**.

![Designer Debug 00](../../../images/designer-debug-00.png)

Debugger buttons are located on the diagram toolbar, above the canvas. Most of them have the following keys: **F9** — add a breakpoint, **F10** — go to the next element, **F11** — enter a composite element, **Shift+F11** — exit a composite element. A breakpoint on a socket is set and removed by right-clicking on the socket. To resume after a pause, use the **Continue** (**F5**) command on the **Backtest** tab.

The debugger buttons:

- ![Designer Debug 01](../../../images/designer-debug-01.png)**Add breakpoint** – to add a breakpoint at the selected element. Elements, for which a breakpoint is added, are highlighted with a red border.
- ![Designer Debug 02](../../../images/designer-debug-02.png)**Delete breakpoint** – to delete a breakpoint.
- ![Designer Debug 03](../../../images/designer-debug-03.png)**Next element** – when the breakpoint is triggered, moves to the next element of the scheme.
- **Step to out** – when the breakpoint is triggered, moves to the output of the current element, is used to check the values, passed at the element output.
- ![Designer Debug 04](../../../images/designer-debug-04.png)**Step in** – when the breakpoint is triggered, moves inside the composite element. Automatically opens the composite element scheme and stops at the element to which the data is first transmitted.
- ![Designer Debug 05](../../../images/designer-debug-05.png)**Step out** – when the breakpoint is triggered and is within the composite element, it exits one level up where an open composite element is used.
- ![Designer debugging 06](../../../images/designer-debug-06.png) **Continue** – continues execution until the next breakpoint is reached. Until the backtest starts, **Start** is displayed in its place.

## Find the incorrect branch

Start at the output of the candle block. Check the timestamp and instrument. Inspect both inputs of the comparison block, write down the upper and lower values, and work out the result by hand. If the condition triggers in the opposite direction, check the order of the connections.

Pause the calculation, correct the branch, and restart the same interval. The **Continue** command after a pause preserves the accumulated data from the current backtest.

![Candle value at a diagram breakpoint](../../../images/designer-debug-socket.png)

## Recommended content

[Break points](debugging/break_points.md)
