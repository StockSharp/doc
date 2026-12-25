# Chart

![Designer Panel graphics 00](../../../../../../images/designer-panel-graphics-00.png)

The **Chart panel** cube sends data to one area of the [Chart](../../../../user_interface/components/chart.md) panel. Select the cube and open **Advanced settings** to find the **Chart elements** group.

Click **Add** (+) in the row for candles, indicators, orders, or trades. Connect the data source to the new input on the cube.

![Add a series](../../../../../../images/designer-panel-graphics-01.png)

Select a series in its row and click **Properties** to change its settings. Click **OK** to apply the edits.

![Settings for a chart series](../../../../../../images/designer-panel-graphics-03.png)

Select a series and click **Remove** (×). This removes the series input and its connection.

![Remove the selected series](../../../../../../images/designer-panel-graphics-02.png)

The horizontal and vertical rows show how many axes each direction uses. Click the pencil (**Edit**) to open the axis list. Click the circular arrow (**Reset**) to remove custom axes and keep the default axis.

![Designer Panel graphics 04](../../../../../../images/designer-panel-graphics-04.png)

The [Chart](../../../../user_interface/components/chart.md) panel displays all the data received in the **Chart panel** cubes. For different series of candles, you need to take different **Chart panel** cubes. At that, the charts will be placed one above the other, but only the corresponding graphic elements (candle series, indicator, trades, etc.) will be displayed on each one. The example shows that the top chart displays candles, two indicators and trades, which correspond to four input parameters of the top cube. Only candles are shown on the bottom chart. For more information about the [Chart](../../../../user_interface/components/chart.md) panel, see [Chart](../../../../user_interface/components/chart.md) section.

## How to connect the first series

In the **Chart panel**, add a candlestick series. Connect the output **Candles** to the newly appeared input and open the **Chart** component. After starting the application, hover over a specific candle. In the legend, verify the open, high, low, close, and volume values against [the data of this interval](../../schema_samples/display_candles_on_chart.md).

![Time, prices and volume in the candle legend](../../../../../../images/designer-candle-legend.png)

## Recommended content

[Crossing](crossing.md)
