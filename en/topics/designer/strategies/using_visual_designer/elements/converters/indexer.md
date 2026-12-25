# Indexer

> [!NOTE]
> This page documents a legacy block omitted from the current Designer palette.

The element is used to get an element from a collection with the specified index. 

### Incoming sockets

- **Any data** – the collection of elements.

### Outgoing sockets

- **Any data** - the element from the collection with the index specified in the parameters.

### Parameters

- **Index** - the index of the required element.

## How to get a level in a new diagram

To read the market depth level, use the [Converter](converter.md) with type **Market depth**. In the **Property** field, set `Bids[2].Price` and click **Apply**. This is the third buy price. For the volume at the same level, specify `Bids[2].Volume`. If there are fewer than three levels, no output event will occur. This method is suitable for [level selection](../../schema_samples/get_order_book_price_level.md), but does not replace arbitrary access to any collection.

![Third bid price read from the order book](../../../../../../images/designer-depth-property.png)

## Recommended content

[Converter](converter.md)
