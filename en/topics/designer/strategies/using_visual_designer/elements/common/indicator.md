# Indicator

![Designer Indicator 00](../../../../../../images/designer-indicator-00.png)

This block is used for calculating indicator values.

## Incoming Sockets

- **Any Data** – a specific type of data based on which the selected indicator should be calculated (depending on the indicator, this could be a numerical value, candle, etc.).

## Outgoing Sockets

- **Indicator** – the calculated indicator value, which can be used for display on the chart panel or further calculations.

## Parameters

- **Indicator Type** - a parameter used to select the desired indicator, and several additional parameters that correspond to the selected indicator type. The set of these parameters changes when the selected indicator type changes.
- **Final** - pass only [final values](../../../../../api/indicators.md) of the indicator.
- **Formed** - pass only values when the indicator is fully [formed](../../../../../api/indicators.md).

![Designer Indicator 01](../../../../../../images/designer-indicator-01.png)

## When does an indicator start producing values?

Feed the same series of closed candles to two SMAs with periods of 3 and 7. Enable **Formed** for both indicators. Create two lines on the chart and connect each separately. The first SMA is ready on the third candle and the second on the seventh. Compare the mean of the three closing prices with the first line. Switch the price field to **Highest price** to use candle highs instead.

![Two moving averages with different periods in the legend](../../../../../../images/designer-sma-warmup.png)

## See Also

[List of Indicators](../../../../../api/indicators/list_of_indicators.md)
[Logical Condition](logical_condition.md)
