# 注釈

[S#](../../../api.md) は、テキスト、線などの形式でチャートに注釈を追加する機能を提供します。

[Terminal の対話型描画ツール](../../../terminal/user_interface/components/chart.md)

## Avalonia

Avalonia では `ChartControl.DrawingTool` でツールを選択します。コードで描く場合は `ChartAnnotationData` に最初の 2 点を設定し、残りを `AdditionalPoints` に順番に渡します。次の例では、時間軸のある既存の領域に ABCD を追加します。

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

![ABCD の 4 点と左側で選択中の消しゴム](../../../../images/gui-chart-panel-tools.png)

[ツールバーと描画ツール](candle_chart_panel.md)

## WPF の例

![注釈 のスクリーンショット](../../../../images/chart-annotations.png)

注釈の追加は、チャートに他の情報を追加する場合と同じです。まず [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) を作成し、チャート領域に追加する必要があります。

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

その後、[AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData) クラスの新しいインスタンスを初期化し、その中で注釈を記述して、チャートに描画するために [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** メソッドへ渡す必要があります。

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
	Text = "新しい注釈",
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
