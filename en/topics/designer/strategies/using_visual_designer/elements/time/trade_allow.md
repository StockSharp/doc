# Is Trading Allowed

![Designer TradeAllowedDiagramElement 00](../../../../../../images/designer-tradealloweddiagramelement-00.png)

This block is used to check if trading is currently allowed. The following conditions are checked:

- All strategy subscriptions to market data must be in [Online](../../../../../api/market_data/subscriptions.md) state (receiving real-time data).
- All indicators must be [formed](../../../../../api/indicators.md).
- The strategy should work in full trading mode.
- In [trading mode](../../../../live_execution/user_interface.md), the time of the entry event must not be earlier than the strategy start time. An event with the same timestamp is allowed.

### Incoming Sockets


- **Trigger** - the signal that determines the moment when the check should be performed.

### Outgoing Sockets


- **Flag** - a flag that determines whether the trading session is active.

## Readiness and schedule

Connect **Working time** and **Is trade allowed** to different inputs of **AND**. Compare the result on the first candles while SMA is being calculated. If the check is triggered by the candle itself, it may pass before the moving average is updated. Trigger a signal from the output of the moving average and repeat the test. A positive response indicates the strategy's readiness at the moment of checking and does not, by itself, confirm order submission.

![Separate checks for session hours and strategy readiness](../../../../../../images/designer-trading-readiness.png)

## See Also

[Current Time](current_time.md)
