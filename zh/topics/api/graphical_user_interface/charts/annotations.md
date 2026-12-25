# 注释

[S#](../../../api.md) 提供了以文本、线条等形式向图表添加注释的功能。

[Terminal 交互式绘图工具](../../../terminal/user_interface/components/chart.md)

## Avalonia

在 Avalonia 中，使用 `ChartControl.DrawingTool` 选择交互式工具。通过代码绘图时，在 `ChartAnnotationData` 中设置前两个点，再通过 `AdditionalPoints` 按顺序传入其余锚点。以下示例在已有时间轴的窗格中添加 ABCD。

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

![ABCD 的四个点和左侧选中的橡皮擦](../../../../images/gui-chart-panel-tools.png)

[工具栏和绘图工具](candle_chart_panel.md)

## WPF 示例

![注释 截图](../../../../images/chart-annotations.png)

添加注释与向图表添加其他信息的方式相同。首先你需要创建 [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) 并将其添加到图表区域：

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

之后，您需要初始化一个新的 [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData) 类实例，在其中描述注释，并将其传递给 [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** 方法以在图表上绘制:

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
	Text = "新注释",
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
