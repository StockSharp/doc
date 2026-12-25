# Compressing Candles from Ticks

Select an instrument from market data that has preserved ticks. Specify the minute interval and set **Build from → Ticks**. Repeat the search. Verify the open price against the first trade, the close price against the last trade, the high and low against all prices in the interval. Volume equals the sum of volumes of all trades.

Build a five-minute candle and compare its volume with the sum of the five one-minute candles it covers. Use only complete intervals. If the last candle is missing at the right boundary, check the [completion condition](../strategies/using_visual_designer/elements/data_sources/candles.md).

![Candle built from ticks for the selected interval](../../../images/designer-candles-from-ticks.png)

> [!Video https://www.youtube.com/embed/hSvD3JBuUGE]
