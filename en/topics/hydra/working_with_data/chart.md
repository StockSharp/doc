# Chart

Open **Market Data → Chart**. Select a security and the start and end dates. On the vertical toolbar on the left, choose a time frame for which you have stored candles. Click **Find**. To interrupt loading, click **Stop**.

![Five-minute BTCUSDT candles on Binance for December 18, 2026](../../../images/hydra-chart-pane-00.png)

## Price and volume

Drag the short handle in the middle of the divider down to give the price chart more room. Use the checkbox next to a series in the legend to show or hide it. The pane keeps its height.

![The resized price and volume panes share a time axis](../../../images/hydra-intraday-chart-volume.png)

To check a candle against the [table](view_and_export/candles.md), select the same security, date and time frame in the table. Point to a candle and find the row with the same opening time. Compare the open, high, low, close and volume.

## Add ADX

1. Click **ƒx** on the left toolbar and choose **Add panel**. A pane with its own scale appears below volume.
2. Right-click inside the new pane and choose **Indicator…**.
3. Search for **ADX**, select the result and leave **Period** at 14. For a single series, keep **Auto select candles** checked. If the chart has several series, clear the checkbox and select the candles you want after clicking **OK**.

![ADX with a period of 14 and automatic candle selection](../../../images/hydra-chart-adx-picker.png)

Hydra calculates [ADX](../../api/indicators/list_of_indicators/adx.md) from the selected candles. The lower pane shows three lines. ADX measures trend strength, while DI+ and DI− let you compare upward and downward movement. Drag the divider above the indicator up to see the lines in more detail.

![BTCUSDT candles, volume and the ADX, DI+ and DI− lines on the same time axis](../../../images/hydra-chart-adx.png)

To [calculate and export indicator values](view_and_export/indicators.md), open the separate indicator table. For drawing tools, see the [Terminal chart](../../terminal/user_interface/components/chart.md).

## See also

[Candle Generation](candles_generation.md)

[View and export](view_and_export.md)
