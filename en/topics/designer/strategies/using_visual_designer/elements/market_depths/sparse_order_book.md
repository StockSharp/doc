# Sparse order book

![Designer Sparse order book 01](../../../../../../images/designer-sparse-order-book-01.png)

![Designer Sparse order book 00](../../../../../../images/designer-sparse-order-book-00.png)

The cube fills gaps on both sides of the order book and between the best bid and ask. The inserted levels have zero volume. With a price step of 1, the screenshot shows inserted levels at 98 and 101.

### Incoming sockets

- Order book – the original order book.

### Outgoing sockets

- Order book – the order book with the missing levels filled in.

### Parameters

- **Price range** – the step between inserted levels, in price units.

## Recommended content

[IV book](../options/iv_book.md)
