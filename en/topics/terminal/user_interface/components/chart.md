# Chart

The **Chart** component allows you to draw candles and indicators for the selected instrument. 

![Terminal Panel graphics 00](../../../../images/terminal-panel-graphics-00.png)

In Avalonia the toolbar runs down the left side of the chart. In a short window, move the pointer over the toolbar and scroll the wheel. The bottom button fits all loaded data into view.

Choose the price display and candle interval at the top. **ƒx** opens the menu for adding chart elements. Use the two panes with a plus sign to add a pane below the price chart, for example for an indicator.

In the middle are shortcuts for a trend line, Fibonacci retracement, pen and highlighter. Click the shapes icon below the highlighter to choose another drawing tool.

Click **…** near the bottom to toggle the legend and crosshair, change scaling, copy the image or save a PNG. Trading commands depend on the host application.

Use the **ƒx** menu or right-click the chart area where you want to add candles, indicators, orders or your own trades.

The upper-left corner of each chart shows all graphical elements added to the chart. If you clear the checkbox for a graphical element, that element is hidden.

Clicking the gear icon opens the settings for the graphic element.

![Candle series settings](../../../../images/terminal-candle-series-settings.png)

## How to load earlier candles

Click an empty part of the chart and press **Home**. At the left edge of the loaded data, Terminal asks the source for earlier history. Wait for the response. To see the new start, press **Home** again or drag the chart to the right from a gap between candles.

On the half-hour chart, the first visible date moved from December 10 to November 29, then to November 19 on the next scroll. Check the time axis labels and the interval in the legend. Zooming also changes the number of visible candles.

![Thirty-minute candles after loading earlier history](../../../../images/terminal-chart-older-history.png)

The **End** key returns to the last candles. If the start does not shift, check the graph focus, connection, and whether the source has earlier history. Lines of indicators on the loaded data series may appear after the candles, since the full period is required for calculation.

## Indicator series and chart area settings

Open the gear in the legend. Start with the period and line color. For additional fields, enable **Advanced settings**. Two instances of the same indicator can be distinguished by the period in the label and color.

![Period and color settings for one of two moving averages](../../../../images/terminal-indicator-basic.png)

Adjust the height of the area between charts. Dragging the price scale changes the vertical scale. To temporarily compare series, uncheck the legend item. To restore the line, check the same legend item without reconfiguring.

## Trading from the chart

You can place, move and cancel orders from the chart. First, turn on the **Place orders from chart** switch in the **…** menu, and in its drop-down settings specify the **Security**, the **Portfolio** and the order volume.

- A buy order is placed with **Ctrl+Left mouse button** at a price on the chart, and a sell order with **Ctrl+Right mouse button**.
- Your active orders are drawn on the chart as lines at their prices. A line can be grabbed and dragged to another price — the order will be moved; the cross at the line cancels the order. The **Cancel orders** button cancels all orders of the chart.
- The **Show quick orders panel** button displays a panel over the chart with the **Sell** button at the best bid and the **Buy** button at the best ask, the spread between them and the order volume. The panel can be dragged anywhere on the chart.

![Terminal Panel graphics 01](../../../../images/terminal-panel-graphics-01.png)

> [!WARNING]
> Orders from the chart are sent directly to the trading venue without confirmation. Hiding the quick input panel keeps mouse trading enabled. After verification, uncheck the flag **Place orders from chart** and check the list of active orders.

## Chart settings

The **Settings** button in the **…** menu opens the settings window of the whole chart: auto scroll and auto scale, the legend, the view area, the crosshair, the tooltip, the values on the axes, the FPS statistics and the time zone in which the time scale is labeled.

Right-click on the panel to hide or show extra buttons. The chart retains this setting.

The **Clipboard (as image)** button copies the chart picture so that you can paste it into a message or a document. A right-click on a chart element opens a menu with the **Element parameters…** and **Delete** items; the chart area menu has **Settings → Chart area…** and **Remove panel**. A panel under the chart can also be closed with the cross in its header.

The chart is scrolled with the **←** and **→** arrows, the **Home** and **End** keys go to the beginning and the end of the data, and **+** and **−** change the scale.

The mouse wheel zooms around the pointer. Hold **Shift** while scrolling to move the time range or **Ctrl** to move the price range. Drag from an empty spot on the plot with the left mouse button to move the view on both axes.

Double-click an empty spot on the plot or the time axis to show all loaded data. Double-click the price axis to fit the price range to the data in view and keep the selected time range.

![Terminal chart settings window](../../../../images/terminal-panel-graphics-02.png)

## Choose a price view

Open the style selector on the chart toolbar. Candles and OHLC bars show all four prices per period. Choose the closing price line to compare closes without candle wicks. You can also plot the open, high or low, switch to an area chart or use point and figure.

For the box chart and cluster profile, enable **Volume profile** when adding the candle series. A series built from trades then includes the volume at each price level.

![Candle styles in Terminal](../../../../images/designer-schedule-04.png)

For a box chart, candles can also be grouped; the grouping order is set in the fields: the multiplier of the 2nd timeframe and the multiplier of the 3rd timeframe.

![Box chart grouping](../../../../images/designer-schedule-05.png)

## Mark up a price move

Open **Drawing tools** on the chart toolbar. Place all the points of a drawing in the same pane. If an indicator sits below the price chart, finish your drawing in the price pane.

- **Parallel channel.** Click two lows to define the first boundary. Click a high to set the width. Choose a flat channel for a horizontal second boundary.
- **Fibonacci retracement.** Mark the start and end of the move. For an extension, add a third point at the end of the pullback. The menu also includes time zones, arcs, circles and wedges.
- **Long or short position.** Mark the entry, risk level and target. The drawing displays the risk-to-reward ratio. Placing the drawing sends no order.

On this one-minute `BTCUSDT@BNBFT` chart, the channel on the left marks a rising move. On the right the target for the long position is 1.5 times as far from entry as the risk level.

![Parallel channel and the risk and reward zones on a candlestick chart](../../../../images/chart-channel-risk.png)

Switch the same series to a closing price line. Mark the top of a downswing and then its low. The 50% level sits halfway between the two prices.

![Fibonacci retracement levels on the closing price line](../../../../images/chart-close-fibonacci.png)

### Patterns and anchor points

Under **Harmonic patterns**, select **ABCD**. Click four price turning points in the order A, B, C, D. For **XABCD**, start with X. An Elliott triangle takes six points from 0 to E. Place all points of a drawing in the same pane.

![Four ABCD points with the eraser active on the left](../../../../images/gui-chart-panel-tools.png)

Under **Fibonacci**, choose **Fibonacci circles**. The first point sets the centre and the second sets the outer radius. To draw a sector, mark the centre and the two sides of the angle. For an arc, mark the two ends and set the curvature with the third point.

![Fibonacci circles on the left and a sector on the right](../../../../images/chart-fibonacci-circles.png)

### Freehand drawing and erasing

Hold the left mouse button and drag the pen across the chart. The highlighter leaves a translucent stroke so the candles remain visible. For a polyline, click each vertex and press **Enter**.

![Highlighting the highs and tracing the lows with the pen](../../../../images/chart-freehand.png)

Click a line with the eraser or drag across several drawings. Press **Esc** to put the eraser away. The trash button clears all editable drawings. Lock any drawing you want to keep in the objects list. **Ctrl+Z** restores the whole cleared group in one step and **Ctrl+Y** clears it again.

### Edit a drawing

Select the shape and drag an anchor. Double-click to edit its settings. Use the drawings list to find an overlapping object, hide it, lock it in place or duplicate it.

**Esc** cancels a drawing in progress. **Delete** removes the selection.

![Chart drawings in Terminal](../../../../images/terminal-chart-annotations.png)

## See also

[Orders](../../../designer/user_interface/components/orders.md)
