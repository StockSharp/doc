# Chart

The **Chart** component contains all the **Chart panel** cubes that are in the strategy. For example, if the strategy uses two **Chart panel** cubes, then in the **Chart** component 2 charts are displayed, as in the figure.

![Designer Panel graphics 04](../../../../images/designer-panel-graphics-04.png)

The top left corner of each chart shows all the graphical elements added to the chart. If you clear the check box on the graphic element, the element will be hidden. Clicking the gear icon opens the settings for the graphic element. Also, you can set up the graphic element in the [Chart](../../strategies/using_visual_designer/elements/common/chart.md) cube properties.

![Candle series settings](../../../../images/designer-candle-series-settings.png)

## Choose a price view

Open the style selector on the chart toolbar. Candles and OHLC bars show all four prices per period. Choose the closing price line to compare closes without candle wicks. You can also plot the open, high or low, switch to an area chart or use point and figure.

![Candle cluster profile](../../../../images/designer-cluster-profile.png)

For a box chart candles can be additionally grouped, the grouping order is set in the fields: the multiplier of the 2nd timeframe, the multiplier of the 3rd timeframe.

![Box chart with grouped candles](../../../../images/designer-box-chart.png)

The **Clipboard (as image)** button on the button bar copies the chart picture so that you can paste it into a message or a document. A right-click on the button bar itself opens the list of its buttons: clearing a check box hides the button, selecting it brings the button back; which buttons are shown is saved together with the chart. The chart settings window, the crosshair and the scroll and zoom keys are described in the Terminal [Chart](../../../terminal/user_interface/components/chart.md) section.

## Mark up a price move

To review an entry after a run, open the drawing tools and mark the entry, risk level and target. The [chart guide](../../../terminal/user_interface/components/chart.md) covers channels, Fibonacci levels, position drawings and editing.

You can add and move drawings on the chart of a completed backtest. Double-click a drawing to open its settings. Starting a new backtest clears the previous drawings.

On the results chart, open the shapes menu on the left. To review a reversal, select ABCD and mark four turning points. Circle an entry with the pen or highlight part of the move.

[Toolbar and drawing tools](../../../api/graphical_user_interface/charts/candle_chart_panel.md)

![Designer chart with drawings](../../../../images/designer-schedule-03.png)

## Inspect a signal across two chart areas

Move the oscillator to a separate area and connect it to the same candle stream. Assign distinct line colors and series names. Drag the area divider to increase the oscillator's height. Dragging the price scale changes the axis scale.

Set the candle pointer and compare the time in the legend with the trade table. In the example, the purchase at 18:26 for 324.91 falls within the five-minute candle starting at 18:25. If the marker closes the line, temporarily hide the series in the legend.

![Candles, moving averages and fills on the chart](../../../../images/designer-signal-chart.png)

## Recommended content

[Orders](orders.md)
