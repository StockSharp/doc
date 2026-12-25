# Anotações

[S#](../../../api.md) fornece a possibilidade de adicionar anotações ao gráfico na forma de texto, linhas, etc.

[Ferramentas interativas de desenho no Terminal](../../../terminal/user_interface/components/chart.md)

## Avalonia

No Avalonia, escolha uma ferramenta com `ChartControl.DrawingTool`. Para desenhar por código, defina os dois primeiros pontos em `ChartAnnotationData` e passe os restantes por ordem em `AdditionalPoints`. O exemplo adiciona ABCD a uma área existente com eixo temporal.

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

![Os quatro pontos de ABCD com a borracha ativa à esquerda](../../../../images/gui-chart-panel-tools.png)

[Barra e ferramentas de desenho](candle_chart_panel.md)

## Exemplo para WPF

![Captura de ecrã de Anotações](../../../../images/chart-annotations.png)

Adicionar anotações é igual a adicionar qualquer outra informação ao gráfico. Primeiro, é necessário criar [ChartAnnotation](xref:StockSharp.Xaml.Charting.ChartAnnotation) e adicioná-lo à área do gráfico:

```cs
var _annotation = new ChartAnnotation { Type = ChartAnnotationTypes.BoxAnnotation };
Chart.AddElement(chartArea, _annotation);
		
```

Depois disso, é necessário inicializar uma nova instância da classe [AnnotationData](xref:StockSharp.Xaml.Charting.ChartDrawData.AnnotationData), na qual se descreve a anotação, e passá-la para o método [IChart.Draw](xref:StockSharp.Charting.IThemeableChart.Draw(StockSharp.Charting.IChartDrawData))**(**[StockSharp.Charting.IChartDrawData](xref:StockSharp.Charting.IChartDrawData) data **)** para desenhar no gráfico:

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
	Text = "Nova anotação",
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
