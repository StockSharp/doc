# Notification

![Designer Notice 00](../../../../../../images/designer-notice-00.png)

Block sends a notification when data arrives at its input socket. The value is converted to a string via `ToString`. You can connect a [Variable](../data_sources/variable.md) to send a constant text, attach trade or candle streams to get their descriptions, or use the [String Formatter](string_format.md) and [String Concatenation](string_concat.md) blocks to prepare a custom message.

### Incoming sockets

- **Message** - data to send. Any value is accepted and converted to a string.

### Parameters

- **Type** - how to send the message: by sound, by a pop-up window, to a log file or to Telegram. The methods are described in the [Notifications](../../../../../terminal/notifications.md) section.
- **Telegram** - channel used for Telegram notifications.
- **Header** - the header of the message.

## Test notifications on historical data

For local testing, select a log entry and set a recognizable header, for example **Tick check**. Open **Logs** and enable warnings. Compare the log line timestamp with the market event timestamp within the message. Previous log entries are retained on subsequent restarts.

To view a single message instead of a notification for each tick, skip the trigger through [Flag](../common/flag.md). The condition activation can be verified by checking the log entry. External delivery is not verified by this test.

![Sending a notification from the diagram](../../../../../../images/designer-alert-log.png)

## Recommended content

[String Formatter](string_format.md)
[String concat](string_concat.md)
[Notifications](../../../../../terminal/notifications.md)
