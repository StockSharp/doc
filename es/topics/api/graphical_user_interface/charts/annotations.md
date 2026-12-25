# Anotaciones

[S#](../../../api.md) proporciona la posibilidad de agregar anotaciones al gráfico en forma de texto, líneas, etc.

[Herramientas interactivas de dibujo en Terminal](../../../terminal/user_interface/components/chart.md)

## Avalonia

En Avalonia, seleccione una herramienta mediante `ChartControl.DrawingTool`. Para dibujar por código, defina los dos primeros puntos en `ChartAnnotationData` y pase los demás en orden en `AdditionalPoints`. El ejemplo añade ABCD a un área existente con eje temporal.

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

![Los cuatro puntos de ABCD con la goma de borrar activa a la izquierda](../../../../images/gui-chart-panel-tools.png)

[Barra y herramientas de dibujo](candle_chart_panel.md)

## Ejemplo para WPF

![Captura de Anotaciones](../../../../images/chart-annotations.png)

Las anotaciones se agregan de la misma manera que cualquier otra información al gráfico. Primero debe crear [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) y agregarlo al área del gráfico:

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

Después, debe inicializar una nueva instancia de la clase [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData), describir en ella la anotación y pasarla al método [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**datos [StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) **)** para dibujarla en el gráfico:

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
	Text = "Nueva anotación",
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
