# Orders

The **Orders** component is a table with orders, which displays complete information about all the orders.

There are two buttons above the table: **Cancel** cancels the selected order, and **Cancel all orders** cancels all active ones. Next to them is a list of which orders to show in the table: all, active, executed or rejected.

![Terminal orders panel](../../../../images/terminal-orders-00.png)

When you right click the mouse button on the order, a panel appears with which you can register a new order, cancel or change the selected order.

![Terminal Quick start 04](../../../../images/terminal-quick-start-04.png)

When you click the **Order Registration** button, a window appears. To register a new order, fill it out and click **Send**.

![Terminal OrderPanel 01](../../../../images/terminal-order-panel-01.png)

When you click the **Change Order** button, a window appears. To change the order, make the required changes and click **Send**.

![Terminal OrderPanel 02](../../../../images/terminal-order-panel-02.png)

## Where did the order go?

After removing the order, switch the filter from active orders to all and find the row by number. Check the status, original quantity, and remaining amount. Open [trades](trades.md) and locate the fills for the same order. A fully filled order and the canceled order will both disappear from the active list, but they will change positions differently.

For mass cancellation, pre-fix the instrument and portfolio. After receiving the response, verify each of the original lines, including orders that have been partially filled.

## Recommended content

[Trades](../../../designer/user_interface/components/trades.md)
