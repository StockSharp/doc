# Charts

Use `StockSharp.Xaml.Charting.Controls.ChartPanel` to display candles, indicators and drawing tools in an Avalonia desktop app. The panel combines a chart with a vertical toolbar on the left. To work with chart areas and series in code, use the [IChart](xref:StockSharp.Charting.IChart) interface.

![Five-minute AAPL candles and SMA 20 above, volume below](../../../images/gui-chart-elements.png)

The screenshot shows three series in two chart areas. Price and the moving average share a scale. Volume uses different units, so it has a separate area and vertical scale. Drag the divider between the areas to resize them. Use the checkbox in the legend to show or hide a series.

## Choose a chart type

| Task | What to use |
|---|---|
| Show open, high, low, and close prices for the interval | [Candlestick chart](charts/candle_chart.md) |
| Overlay an indicator, add an area or change how prices appear | [Chart panel](charts/candle_chart_panel.md) |
| Highlight a range or draw a trend line | [Annotations](charts/annotations.md) |
| Read the volume at each price level within a candle | [Box chart](charts/box_chart.md) |
| Compare how volume is distributed across price levels in adjacent candles | [Clusters](charts/cluster_chart.md) |
| Track strategy performance over time | [Equity curve](charts/equity_curve_chart.md) |
| Compare the value of an options position at different underlying prices | [Position chart](options/position_chart.md) |

## Chart areas and series

An [IChartArea](xref:StockSharp.Charting.IChartArea) defines a region of the chart and its axes. An [IChartElement](xref:StockSharp.Charting.IChartElement) determines how to display a series. Call `CreateArea` to create the area, `AddArea` to add it to the chart and `AddElement` to attach each element.

To display volume below an existing price area, give both areas the same `GroupId`. Use a line element with the `Histogram` style for volume.

```cs
using Ecng.Drawing;
using StockSharp.Charting;

namespace Guide;

public static class VolumeSeries
{
    public static IChartLineElement Add(IChart chart, IChartArea priceArea)
    {
        priceArea.GroupId = "instrument";
        priceArea.Height = 3;

        var area = chart.CreateArea();
        area.GroupId = priceArea.GroupId;
        area.Height = 1;
        area.Title = "Volume";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "Volume";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

Create the areas and elements once. For each new candle, call `chart.CreateData()` to create a batch. Add the candle and the value `(double)candle.TotalVolume` for the `volume` element to the same group, `data.Group(candle.OpenTime)`. Pass the batch to `chart.Draw(data)`. For historical data, you can include several groups in one batch. Each volume bar will line up with its candle.

## Customize the display

- `ShowLegend` controls the legend. `CrossHair` enables the crosshair and `CrossHairAxisLabels` shows its coordinates on the axes.
- `IsAutoScroll` scrolls the window following new data. `IsAutoRange` controls automatic range selection along the time axis. To view already loaded history, you can disable auto-scrolling.
- `ShowOverview` displays the overview strip. It is off in the screenshot.
- `Reset` takes a collection of elements whose data needs to be cleared. When switching instruments, clear the associated series and reset the state of calculated indicators.

See `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs` for an example of configuring axes, indicators, orders and trades. WPF provides [Chart](xref:StockSharp.Xaml.Charting.Chart) and [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel). For web applications, see [JavaScript charts](../javascript_ui/charts.md).
