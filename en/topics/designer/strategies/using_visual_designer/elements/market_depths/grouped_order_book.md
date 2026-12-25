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

## Verify the sum of the volumes

Set the range to 0.02 and compare the first snapshot with the original order book. Sum the volumes of the original levels entering the first group and verify the price at the boundary of the next group. Repeat on the other side and change the range to 0.03.

With an unchanged full snapshot, the sum on each side is preserved. At the end of the control record for `SBER@MICEX`, this amounts to 13,031 on the buy side and 17,386 on the sell side. Do not compare sums after additional depth restriction.

![Grouping orders by price in the order book](../../../../../../images/designer-grouped-depth.png)

## Recommended content

[Sparse order book](sparse_order_book.md)
