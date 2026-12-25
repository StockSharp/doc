# Gráfico Box

En modo `BoxVolume` cada vela aparece como una columna de celdas. Cada celda muestra el volumen negociado en un precio específico durante el intervalo. Esto le permite ver qué precios contribuyeron al volumen total mostrado en el histograma situado debajo de un gráfico estándar.

![Volumen por precio en velas de cinco minutos con los máximos en azul](../../../../images/gui-box-chart.png)

En la vela de 14:15, la celda azul marca el volumen máximo en un nivel de precio único, 628. El perfil a la izquierda de las columnas muestra cómo se distribuye el volumen por precio a través de varias velas.

## Activar el modo Box en Avalonia

Abra el menú de precios en la parte superior de la barra de herramientas izquierda y elija el gráfico Box. En el código, añada primero una serie de velas y después establezca `ChartPanel.SelectedCandleStyle`. Esta propiedad afecta a todas las series de velas del panel. Para cambiar una sola serie, utilice `IChartCandleElement.DrawStyle`.

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class BoxChartExample
{
    public static void Configure(ChartPanel panel, IChartCandleElement candles)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.BoxVolume;
        panel.Chart.VisibleCandleCount = 12;
        candles.ShowHorizontalVolumes = true;
        candles.LocalHorizontalVolumes = true;
    }
}
```

Las configuraciones `FontColor` y `MaxVolumeColor` definen el color de las etiquetas y el resaltado del volumen máximo. `Timeframe2Multiplier` y `Timeframe3Multiplier` especifican el tamaño de los grupos en relación con el tiempo original. Por ejemplo, un multiplicador de `3` para velas de cinco minutos corresponde a un grupo de 15 minutos. Los colores de los grupos se definen mediante `Timeframe2Color`, `Timeframe2FrameColor` y `Timeframe3Color`.

Con `ShowHorizontalVolumes` habilitado, active `LocalHorizontalVolumes` para calcular el perfil por lados a partir de las velas visibles solo. Desactive esta última configuración para incluir todas las velas cargadas.

## Datos necesarios

El gráfico lee [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels). Cada nivel tiene un precio `Price`, un volumen total `TotalVolume`, y volúmenes de compra y venta `BuyVolume` y `SellVolume`. Por ejemplo, si las órdenes iniciadas por compradores resultaron en 400 unidades y las órdenes iniciadas por vendedores resultaron en 228 unidades, el volumen total del nivel es de 628.

Al construir velas a partir de operaciones, establezca `subscription.MarketData.IsCalcVolumeProfile = true` **antes** de llamar a `Subscribe`. Si la fuente proporciona velas ya elaboradas, verifique que complete `PriceLevels`. Los precios OHLC y el volumen total solamente no permiten reconstruir el perfil de volumen de una vela.

Si el etiquete "sin datos" está visible, primero verifique los niveles de vela de entrada. Si las celdas están presentes pero los números no encajan, aumente la escala o disminuya `VisibleCandleCount`.

Véase también [transmisión de vela al gráfico](candle_chart.md) y [representación agrupada](cluster_chart.md).
