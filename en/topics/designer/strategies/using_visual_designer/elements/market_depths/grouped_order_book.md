# Grouped order book

![Designer Grouped order book 01](../../../../../../images/designer-grouped-order-book-01.png)

![Designer Grouped order book 00](../../../../../../images/designer-grouped-order-book-00.png)

The cube combines price levels on each side of the order book and sums their volumes. In the example, the price range is 3. The bids with volume 1 at 100 and volume 2 at 99 become one bid with volume 3 at 100.

### Incoming sockets

- **Order book** - the order book to be grouped.

### Outgoing sockets

- **Order book** - the grouped order book.

### Parameters

- **Price range** - the price range in which orders will be grouped.

## Recommended content

[Sparse order book](sparse_order_book.md)
