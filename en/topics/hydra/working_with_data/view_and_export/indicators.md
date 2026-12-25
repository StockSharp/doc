# Indicators

In the panel that appears, select the instrument, time range of interest, specify the data type from which the indicator will be built, set the [indicator](../../../api/indicators/list_of_indicators.md) and its parameters, and then click the ![hydra find](../../../../images/hydra-find.png) button:

![hydra export indicator](../../../../images/hydra-export-indicator.png)

To view the chart of values, just click the ![hydra candles](../../../../images/hydra-candles.png) button.

![hydra export indicator view](../../../../images/hydra-export-indicator-view.png)

The received values can be [exported to the required format](../export_data.md).

## Calculation verification

For SMA with a period of 3, sum the first three closing prices and divide by 3. For the second complete value, exclude the first closing price and add the fourth. Match points by candle time. When switching from five minutes to fifteen minutes, the same period of 3 now covers 45 minutes instead of 15.

![SMA settings and values by time](../../../../images/hydra-indicator-values.png)
