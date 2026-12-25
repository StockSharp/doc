# Indicators

Terminal uses the StockSharp indicator catalog for technical analysis. The catalog links to individual indicators and explains what each one measures.

See [List of indicators](../api/indicators/list_of_indicators.md)

## Overlay the indicator on price or use a separate area

For a moving average, select the candle area on [the chart](user_interface/components/chart.md) and add an indicator via **ƒx**. Specify the series on which the line will be calculated. For RSI, add a price area below the price, then call up the indicator specifically within that area. Verify that the RSI now has its own scale.

When dealing with multiple series, verify the instrument, interval, and source. A line based on five-minute candles with a 20-period setting and a line with the same period based on fifteen-minute candles cover different historical durations.
