# Gráficos

Use `StockSharp.Xaml.Charting.Controls.ChartPanel` para mostrar velas, indicadores y herramientas de dibujo en una aplicación de escritorio basada en Avalonia. El panel combina un gráfico con una barra lateral vertical a la izquierda. Para trabajar con áreas de gráfico y series mediante código, use la interfaz [IChart](xref:StockSharp.Charting.IChart).

![Velas de cinco minutos de AAPL y SMA 20 arriba, volumen abajo](../../../images/gui-chart-elements.png)

La imagen muestra tres series en dos áreas de gráfico. Precio y la media móvil comparten una escala. El volumen utiliza unidades diferentes, por lo que tiene un área separada y una escala vertical. Arrastre el divisor entre las áreas para modificar su tamaño. Utilice la casilla de verificación en la leyenda para mostrar u ocultar una serie.

## Elegir una vista

| Tarea | Qué usar |
|---|---|
| Mostrar los precios de apertura, máximo, mínimo y cierre del intervalo | [Gráfico de velas](charts/candle_chart.md) |
| Superponer un indicador, agregar un área o modificar la forma en que aparecen los precios | [Panel de gráfico](charts/candle_chart_panel.md) |
| Destacar un rango o trazar una línea de tendencia | [Anotaciones](charts/annotations.md) |
| Lea el volumen en cada nivel de precio dentro de una vela | [Diagrama de cajas](charts/box_chart.md) |
| Compare cómo se distribuye el volumen a través de los niveles de precio en velas adyacentes | [Clústeres](charts/cluster_chart.md) |
| Seguir la evolución del resultado de la estrategia | [Curva de capital](charts/equity_curve_chart.md) |
| Comparez el valor de una posición de opciones en diferentes precios del subyacente | [Diagrama de posición](options/position_chart.md) |

## Áreas y series

Un [IChartArea](xref:StockSharp.Charting.IChartArea) define una región del gráfico y sus ejes. Un [IChartElement](xref:StockSharp.Charting.IChartElement) determina cómo se muestra una serie. Llame a `CreateArea` para crear el área, `AddArea` para añadirlo al gráfico y `AddElement` para adjuntar cada elemento.

Para mostrar el volumen debajo de un área de precio existente, asigne al mismo `GroupId` a ambas áreas. Utilice un elemento de línea con el estilo `Histogram` para el volumen.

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
        area.Title = "Volumen";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "Volumen";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

Cree las áreas y elementos una vez. Para cada nueva vela, llame a `chart.CreateData()` para crear un lote. Agregue la vela y el valor `(double)candle.TotalVolume` para el elemento `volume` al mismo grupo, `data.Group(candle.OpenTime)`. Pase el lote a `chart.Draw(data)`. Para datos históricos, puede incluir varios grupos en un solo lote. Cada barra de volumen se alineará con su vela.

## Ajustar la visualización

- `ShowLegend` controla la leyenda. `CrossHair` habilita el cuadrante y `CrossHairAxisLabels` muestra sus coordenadas en los ejes.
- `IsAutoScroll` desplaza la ventana siguiendo los nuevos datos. `IsAutoRange` controla la selección automática del rango a lo largo del eje temporal. Para ver la historia ya cargada, se puede desactivar el desplazamiento automático.
- `ShowOverview` muestra la barra de vista general. En la captura está desactivada.
- `Reset` recibe una colección de elementos cuyos datos necesitan ser eliminados. Al cambiar de instrumento, se eliminan las series asociadas y se reinicia el estado de los indicadores calculados.

Vea `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs` para un ejemplo de configuración de ejes, indicadores, órdenes y operaciones. WPF proporciona [Chart](xref:StockSharp.Xaml.Charting.Chart) y [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel). Para aplicaciones web, consulte [gráficos en JavaScript](../javascript_ui/charts.md).
