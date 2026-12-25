# Gráfico de posiciones en opciones

El `OptionPositionChart` en Avalonia muestra cómo cambia una métrica de posición seleccionada en función de los precios del activo subyacente. El eje horizontal representa el precio del activo subyacente, y el eje vertical representa el valor calculado. Dos líneas permiten comparar la valuación actual con la valuación en la fecha de vencimiento.

![Valor actual en azul y al vencimiento en naranja para precios del subyacente de 150 a 210](../../../../images/option-volatility-smile.png)

La captura de pantalla utiliza datos de ejemplo. En `180` la curva azul pasa por `−4,5` y la curva naranja por `−8`. La leyenda muestra los valores en el borde derecho del gráfico, donde el precio subyacente es `210`. Este ejemplo grafica valores precalculados. Para calcularlos para un portafolio, use un modelo de posición.

## Reproducir el gráfico de la captura

Agregue un componente del espacio de nombres `StockSharp.Xaml.Charting.Specialized`. La propiedad `ShowExpiration` habilita la segunda línea.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

Para cada precio, complete el `OptionPositionValuePoint`. En el constructor, se pasan el precio, el valor actual y el valor en la fecha de vencimiento. El método `SetValues` reemplaza los puntos anteriores y selecciona una escala para el rango completo.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.Algo.Derivatives;
using StockSharp.Xaml.Charting.Specialized;

namespace Guide;

public partial class OptionView : UserControl
{
    public OptionView()
    {
        InitializeComponent();
        var points = new List<OptionPositionValuePoint>();

        for (decimal price = 150; price <= 210; price += 2)
        {
            var distance = price - 180m;
            var current = distance * distance / 26m - 4.5m;
            var atExpiry = Math.Abs(distance) - 8m;
            points.Add(new OptionPositionValuePoint(price, current, atExpiry));
        }

        PositionChart.SetValues(points);
    }

    public void ShowDelta(BasketBlackScholes model, decimal assetPrice,
        DateTime currentTimeUtc, DateTime expirationUtc)
    {
        PositionChart.Model = model;
        PositionChart.ChartParam = BlackScholesGreeks.Delta;
        PositionChart.Refresh(assetPrice, currentTimeUtc, expirationUtc);
    }
}
```

## Cálculo con un modelo de valoración

Para representar el delta, pase un modelo de portafolio configurado [modelo de cartera de opciones](xref:StockSharp.Algo.Derivatives.BasketBlackScholes), un precio subyacente positivo y dos marcas de tiempo UTC a `ShowDelta`. El instrumento subyacente debe tener un tamaño de tick positivo. `Refresh` utiliza ese incremento para representar puntos desde el 80% hasta el 120% del precio proporcionado. Sin un modelo, el método no recalcula los valores.

- `ChartParam` define lo que se muestra en el eje vertical. Las opciones disponibles son premium, delta, gamma, theta, vega y rho. El cálculo de volatilidad requiere premium, por lo que el valor `IV` no está disponible aquí.
- `ShowSeparated = true` grafica una serie separada para cada modelo en `Model.InnerModels`. Use `false` para mostrar la posición combinada.
- Después de que cambien los precios, los parámetros del modelo o la composición de la posición, llame nuevamente a `Refresh` con datos actualizados. Para marcar el precio en un gráfico ya construido, use `UpdateAssetPriceAnnotation`.

El ejemplo de WPF en `Samples/06_Strategies/09_LiveOptionsQuoting` muestra el [gráfico de posición](xref:StockSharp.Xaml.Charting.OptionPositionChart) y otro gráfico para la sonrisa de volatilidad.

Véase también [cotización de volatilidad](../../options/volatility_trading.md).
