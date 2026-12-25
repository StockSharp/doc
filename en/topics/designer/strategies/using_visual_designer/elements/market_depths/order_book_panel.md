# Order Book Panel

![Designer Order Book Panel](../../../../../../images/designer-order-book-panel.png)

The cube is designed to display the order book in a specialized graphical component [Order Book](../../../../user_interface/components/order_book.md).

The [Order Book](../../../../user_interface/components/order_book.md) component should be added from the [Components](../../../../user_interface/components.md) group of the **Backtest** or **Trading** tabs. More details about the [Order Book](../../../../user_interface/components/order_book.md) component can be found in the section [Order Book](../../../../user_interface/components/order_book.md).

### Incoming Sockets

- **Order Book** - the order book that needs to be displayed.
- **Order** - an order, the volume of which needs to be displayed in the *Own Volume* column.
- **Order Error** - an error in the registration or cancellation of an order, for which animation needs to be shown.

## Why is the table empty?

Check sequentially the output [order book](order_book.md), connection to the panel, and the selected source of the graphical component. If multiple strategies are open, ensure that the table belongs to the correct document. After completing the test, switch to the adjacent tab and back. The last obtained snapshot should remain visible.

## See Also

[Grouped Order Book](grouped_order_book.md)
