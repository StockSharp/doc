# Order book

![Designer Order Book 00](../../../../../../images/designer-order-book-00.png)

The cube is used to get the order book by the specified instrument.

### Incoming sockets

- **Instrument** - the instrument for which you need to get an order book.

### Outgoing sockets

- **Order book** - changes of the order book from the moment you subscribe to receive the data (the incoming of the instrument to the input of the element).

## From source to table

Check that the storage contains order book snapshots. Connect the output to the input of the [Order Book Panel](order_book_panel.md) and add the **Market depth** component before startup. Select the created panel as the source. At the breakpoint, before the second snapshot is transferred, the table may still display the first one. Compare the data by time.

![Order book source connected to the instrument](../../../../../../images/designer-depth-view.png)

## Recommended content

[Grouped order book](grouped_order_book.md)
