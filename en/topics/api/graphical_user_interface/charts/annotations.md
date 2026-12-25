# Annotations

[S#](../../../api.md) provides the ability to add annotations to the chart in the form of text, lines, etc.

[Interactive drawing tools in Terminal](../../../terminal/user_interface/components/chart.md)

## Avalonia

In Avalonia, set `ChartControl.DrawingTool` to select an interactive tool. To draw from code, set the first two points in `ChartAnnotationData` and pass the other anchors in order through `AdditionalPoints`. This example adds ABCD to an existing pane with a time axis.

```cs
var element = chart.CreateAnnotation();
element.Type = ChartAnnotationTypes.LineAnnotation;
element.IsLegend = false;
chart.AddElement(area, element);

var time = new DateTimeOffset(2026, 3, 10, 10, 0, 0, TimeSpan.Zero);
var data = chart.CreateData();
data.Add(element, new ChartAnnotationData
{
    Tool = ChartDrawingTool.HarmonicABCD,
    X1 = time,
    Y1 = 101m,
    X2 = time.AddMinutes(15),
    Y2 = 106m,
    AdditionalPoints = [(time.AddMinutes(25), 103m), (time.AddMinutes(40), 108m)],
    IsEditable = true,
});
chart.Draw(data);
```

![Four ABCD points with the eraser active on the left](../../../../images/gui-chart-panel-tools.png)

[Toolbar and drawing tools](candle_chart_panel.md)

## WPF example

![ChartAnnotations](../../../../images/chart-annotations.png)

Adding annotations is the same as adding any other information to the chart. First you need to create [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) and add it to the chart area:

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

After that, you need to initialize a new instance of the [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData) class, in which to describe the annotation and pass it to the [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** method for drawing on the chart:

```cs
var data = new ChartDrawData.AnnotationData
{
	X1 = new DateTimeOffset(2017, 10, 02, 8, 30, 0, TimeSpan.FromHours(1)),
	X2 = new DateTimeOffset(2017, 10, 02, 10, 30, 0, TimeSpan.FromHours(1)),
	Y1 = 193.5m,
	Y2 = 194m,
	IsVisible = true,
	Stroke = new SolidColorBrush(Color.FromRgb(0, 0, 255)),
	Thickness = new Thickness(3),
	Text = "New annotation",
	HorizontalAlignment = HorizontalAlignment.Stretch,
	VerticalAlignment = VerticalAlignment.Stretch,
	LabelPlacement = LabelPlacement.Axis,
	ShowLabel = true,
	CoordinateMode = AnnotationCoordinateMode.Absolute,
};
var drawData = new ChartDrawData();
drawData.Add(_annotation, data);
Chart.Draw(drawData);
		
```
