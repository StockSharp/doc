# Chart

The **Chart** panel shows the candles of any instrument that is in the storage. It is opened with the **Market Data → Chart** item or with the **Chart** button on the command bar.

In the row above the chart, you select the **Security** and the period — the start date and the end date — and then click **Find**. The candles are read from the storage and drawn as they are read; **Stop** interrupts the reading, and the line next to the buttons shows how the work is going.

![Hydra chart panel with candles](../../../images/hydra-chart-pane-00.png)

Below is a full-featured chart, the same as in [Terminal](../../terminal/user_interface/components/chart.md): with a button bar, candle styles, indicators and drawing. You can add an [indicator](view_and_export/indicators.md) to the chart, and the **Stop drawing** button stops a long drawing of a large period.

## Compare the chart with the table

Select the same code, date, and interval as when viewing [candles](view_and_export/candles.md). Hover over a candle and match the open time, four prices, and volume with a row in the table. If the table sorting has been changed, find the row by time.

![BTCUSDT candles and volume sharing one time axis](../../../images/hydra-intraday-chart-volume.png)

To give price more space, drag the divider between the areas past the short line in the center. The checkbox in the legend hides a series but does not alter the height of the area.

## See also

[Candle Generation](candles_generation.md)

[View and export](view_and_export.md)
