# String concat

![Designer String Concat 00](../../../../../../images/designer-string-concat-00.png)

The block combines several inputs into a string using a template with placeholders in braces. Each distinct name before the first dot creates one input socket. Use dots to access nested properties and a colon to specify a format.

### Incoming sockets

- Created dynamically from placeholder names. Each socket accepts data of any type.

### Outgoing sockets

- **Text** – the concatenated and formatted string.

### Parameters

- **Template** – string concatenation and formatting template. Editing the template
  updates the list of input sockets.

### Examples

- Template `Price: {price:0.00}, Qty: {qty}` with `price = 10.5` and `qty = 2`
  produces `Price: 10.50, Qty: 2`.
- Template `{time:HH:mm:ss} - {trade.Price}` with sockets `time` and `trade`
  (`trade.Price = 100`) produces `09:15:00 - 100`.
- Template `{side} {volume} @ {trade.Price}` with sockets `side = Buy`,
  `volume = 1`, `trade.Price = 100` produces `Buy 1 @ 100`.

## Two properties of one input

Start with `{t.Price} × {t.Volume}`. Both references start with `t`, so the block has one input. Connect a tick to it. Add `{s}` to the template to create a second input for a prepared string. Use short names in Latin letters.

If all fields are taken from one object, a [string formatter](string_format.md) will suffice. On output, compare the number with the original tick, especially if the volume is fractional.

![String concatenation settings and message template](../../../../../../images/designer-message-template.png)

## Recommended content

[String format](string_format.md)
[Notification](notification.md)
