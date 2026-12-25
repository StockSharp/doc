# Synchronization

![Designer Sync 00](../../../../../../images/designer-sync-00.png)

The Synchronization block is designed to accumulate and synchronize data from various sources (for example, candles from different instruments, different time frames, combinations of candles and transactions) and subsequently issue them when a certain amount is accumulated. This block is useful for creating custom indexes or arbitrage.

## Input Sockets

- **Incoming**: When a new data source is connected, a corresponding outgoing socket and a new incoming socket are automatically created. The number of incoming values is unlimited.

## Parameters

- **Interval** determines the time window each value belongs to. A complete group requires one value from each connected input for the same window.
- **Clear items** clears the stored input values after a complete group is emitted. When this option is off, the latest values can be reused within the same window.

## Usage Examples

1. Creating a custom index for multiple stocks, where you need to consider different time series from various data sources.
2. Arbitrage between different markets using synchronized time data to identify temporal price differences.

In this example, the block matches five-minute candles for `ETHUSDT@BNBFT` and `BTCUSDT@BNBFT`. The converters then extract the closing prices, and `a / b` sends the ETH-to-BTC ratio to the chart. An interval with a missing candle produces no point.

![Designer Sync 01](../../../../../../images/designer-sync-01.png)

## How to wait for both series

Connect completed five-minute candles to the first input, minute candles to the second input. Set the synchronization interval to one minute and enable list clearing. Use outputs with the corresponding numbers.

After the first minute, the price is known only for a short interval. Wait for the completion of the five-minute candle. In the example, both issued candles have an opening time of 10:00. The value for five minutes becomes known later than the first minute.

**Time out** limits the waiting period for an incomplete set after the window expires. Zero leaves the waiting period unrestricted. The timeout is checked based on the arrival time of data. If one side is missing, the expired window may be discarded upon the next update. See [example for quotes](../../schema_samples/get_best_price_for_instrument.md).

![One-minute and five-minute candles before synchronization](../../../../../../images/designer-sync-timeframes.png)
