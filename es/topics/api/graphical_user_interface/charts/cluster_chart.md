# Gráfico de clústeres

El modo `ClusterProfile` muestra el perfil de volumen dentro de cada vela. Cuanto más ancho el ancho, mayor es el volumen de operaciones en un nivel de precio dado. Al examinar las posiciones de los ancho más amplios en velas adyacentes, se puede seguir cómo ha cambiado el precio de mayor volumen.

![Perfiles de velas de cinco minutos con un marco azul en el nivel de mayor volumen](../../../../images/gui-cluster-chart.png)

La línea azul de contorno marca el nivel de precio de mayor volumen en cada vela. En la columna 14:15 rodea el valor 628. El [Diagrama de cajas](box_chart.md) destaca el mismo nivel con un relleno sólido. Ambas vistas utilizan los mismos datos.

## Cambiar a clústeres en Avalonia

Elija la vista de cluster en la parte superior de la barra lateral izquierda. En código, establezca `SelectedCandleStyle` después de agregar la serie de velas. La captura de pantalla muestra 12 velas para que los números sean fáciles de leer.

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class ClusterChartExample
{
    public static void Configure(ChartPanel panel)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.ClusterProfile;
        panel.Chart.VisibleCandleCount = 12;
    }
}
```

Para cambiar solo una de varias series en el panel, establezca su `DrawStyle = ChartCandleDrawStyles.ClusterProfile`. Personalice el aspecto en el [IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement).

| Propiedad | ¿Qué cambia? |
|---|---|
| `ClusterLineColor` | Color de la línea del borde del cluster |
| `ClusterTextColor` | Color del etiqueta de volumen |
| `ClusterColor` | Color del parte neutra del perfil |
| `ClusterMaxColor` | Destacar el nivel con mayor volumen |

## Comprobar los datos de entrada

Cada vela necesita [niveles de precio](xref:StockSharp.Messages.CandleMessage.PriceLevels). Pase el mensaje de la vela con sus niveles al gráfico. Los precios y el volumen total para el intervalo solamente no proporcionan suficiente información para dibujar las bandas.

Para ver la distribución por dirección, revise `BuyVolume` y `SellVolume` en cada nivel. Si la fuente proporciona solo el volumen total, es imposible dividirlo en volúmenes de compra y venta.

[¿Cómo solicitar volumen por niveles?](box_chart.md) · [¿Cómo agregar una serie de velas?](candle_chart.md)
