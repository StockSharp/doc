# Аннотации

[S\#](../../../api.md) предоставляет возможность добавлять аннотации на график в виде текста, линий и др. 

[Интерактивная разметка графика в Terminal](../../../terminal/user_interface/components/chart.md)

## Avalonia

В Avalonia выберите инструмент через свойство `ChartControl.DrawingTool`. При программном построении задайте первые две точки в `ChartAnnotationData`, а остальные передайте в `AdditionalPoints` в порядке построения. Пример добавляет ABCD на существующую область с осью времени.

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

![Четыре точки ABCD и активный ластик на левой панели](../../../../images/gui-chart-panel-tools.png)

[Настройка панели и инструментов](candle_chart_panel.md)

## Пример для WPF

![Снимок экрана: Аннотации](../../../../images/chart-annotations.png)

Добавление аннотаций не отличается от добавления любой другой информации на график. Сначала необходимо создать [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) и добавить его на область графика:

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

После чего необходимо инициализировать новый экземпляр класса [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData), в котором описать аннотацию и передать его в метод [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** для прорисовки на графике:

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
	Text = "Новая аннотация",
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
