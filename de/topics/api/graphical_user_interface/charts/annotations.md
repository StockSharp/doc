# Annotationen

[S#](../../../api.md) bietet die Möglichkeit, Annotationen in Form von Text, Linien usw. zum Diagramm hinzuzufügen.

[Interaktive Zeichenwerkzeuge in Terminal](../../../terminal/user_interface/components/chart.md)

## Avalonia

In Avalonia wählen Sie mit `ChartControl.DrawingTool` ein Werkzeug. Beim Zeichnen per Code setzen Sie die ersten zwei Punkte in `ChartAnnotationData` und übergeben die übrigen der Reihe nach in `AdditionalPoints`. Das Beispiel zeichnet ABCD in einen vorhandenen Bereich mit Zeitachse.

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

![Vier Punkte des ABCD-Musters mit aktivem Radierer links](../../../../images/gui-chart-panel-tools.png)

[Werkzeugleiste und Zeichenwerkzeuge](candle_chart_panel.md)

## Beispiel für WPF

![Annotationen Bildschirmfoto](../../../../images/chart-annotations.png)

Das Hinzufügen von Annotationen erfolgt genauso wie das Hinzufügen anderer Informationen zum Diagramm. Zunächst müssen Sie eine [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) erstellen und dem Diagrammbereich hinzufügen:

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);

```

Danach müssen Sie eine neue Instanz der Klasse [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData) initialisieren, in der die Annotation beschrieben wird, und sie zum Zeichnen an die Methode [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** übergeben:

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
	Text = "Neue Annotation",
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
