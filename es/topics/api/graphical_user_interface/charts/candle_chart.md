# Gráfico de velas

En Avalonia, agregue un `ChartPanel`, cree una zona de precios y asocie una serie de velas a ella. Los datos para la representación pueden leerse de un repositorio o obtenerse a través de un conector. En ambos casos, una vela corresponde a una marca de tiempo en el gráfico.

![Velas de cinco minutos de AAPL con leyenda y barra de herramientas a la izquierda](../../../../images/gui-chart-sample.png)

En el cuadro, `m5` indica un intervalo de cinco minutos. En la leyenda, `O`, `H`, `L` y `C` muestran la apertura, el máximo, el mínimo y el cierre. `Vol` es el volumen correspondiente a ese intervalo. El panel y la suscripción deben usar el mismo intervalo.

## Panel del gráfico en Avalonia

En el proyecto con componentes de StockSharp y [tema Avalonia](../themes_light_and_dark.md), crea `CandleView.axaml`. El parámetro `x:Name` proporciona acceso al panel en el código de la vista.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## Velas y media móvil

Cree la serie una sola vez en `CandleView.axaml.cs`. Este ejemplo superpone una media móvil simple (SMA) de 20 períodos a las velas. Desmarque la casilla de la leyenda para ocultar la línea de la SMA.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.Algo.Indicators;
using StockSharp.Charting;
using StockSharp.Messages;

namespace Guide;

public partial class CandleView : UserControl
{
    public static readonly TimeSpan Interval = TimeSpan.FromMinutes(5);

    private readonly IChart _chart;
    private readonly IChartCandleElement _candles;
    private readonly IChartIndicatorElement _average;
    private readonly SimpleMovingAverage _sma = new() { Length = 20 };

    public CandleView()
    {
        InitializeComponent();
        PricePanel.SelectedTimeFrame = Interval;
        _chart = PricePanel;
        _chart.ShowLegend = true;

        var area = _chart.CreateArea();
        _chart.AddArea(area);

        _candles = _chart.CreateCandleElement();
        _average = _chart.CreateIndicatorElement();
        _average.FullTitle = "SMA 20";
        _chart.AddElement(area, _candles);
        _chart.AddElement(area, _average);
    }

    public void Append(IEnumerable<ICandleMessage> candles)
    {
        var data = _chart.CreateData();
        foreach (var candle in candles)
        {
            if (candle.State != CandleStates.Finished)
                continue;

            var point = data.Group(candle.OpenTime);
            point.Add(_candles, candle);

            var value = _sma.Process(candle);
            if (_sma.IsFormed)
                point.Add(_average, value);
        }

        _chart.Draw(data);
    }

    public void ClearSeries()
    {
        _chart.Reset([_candles, _average]);
        _sma.Reset();
    }
}
```

Envíe las velas completas de un instrumento en orden ascendente de `OpenTime` al `Append`, sin duplicados. Para el historial, envíe la secuencia completa. Una llamada a `Draw` actualizará ambas series en un solo lote. El primer punto de la SMA aparece después de veinte velas. Para realizar un nuevo cálculo, llame a `ClearSeries` para asegurarse de que los valores anteriores no afecten el promedio.

## Suscribirse a las velas

El siguiente ejemplo utiliza un conector ya conectado. Al crear una suscripción, especifique el instrumento y el inicio del período en UTC. Sin `To`, la suscripción puede pasar de la historia a las velas nuevas si el origen soporta ambos modos.

```cs
using System;
using Avalonia.Threading;
using StockSharp.Algo;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public sealed class CandleFeed : IDisposable
{
    private readonly Connector _connector;
    private readonly CandleView _view;
    private readonly Subscription _subscription;
    private bool _disposed;

    public CandleFeed(Connector connector, CandleView view,
        Security security, DateTime fromUtc)
    {
        _connector = connector;
        _view = view;
        _subscription = new Subscription(CandleView.Interval.TimeFrame(), security)
        {
            From = fromUtc
        };
        _subscription.MarketData.IsFinishedOnly = true;

        _connector.CandleReceived += OnCandle;
        try
        {
            _connector.Subscribe(_subscription);
        }
        catch
        {
            _connector.CandleReceived -= OnCandle;
            throw;
        }
    }

    private void OnCandle(Subscription subscription, ICandleMessage candle)
    {
        if (subscription != _subscription)
            return;

        Dispatcher.UIThread.Post(() =>
        {
            if (!_disposed)
                _view.Append([candle]);
        });
    }

    public void Dispose()
    {
        if (_disposed)
            return;

        _disposed = true;
        _connector.CandleReceived -= OnCandle;
        _connector.UnSubscribe(_subscription);
    }
}
```

Cree un `CandleFeed` en el hilo de la interfaz y manténgalo durante toda la vida del ventanilla. Al cambiar de instrumento, elimine el anterior `CandleFeed`, limpie la serie y suscriba nuevamente. Llame a `Dispose` cuando se cierre la ventana. Verificar la suscripción en `OnCandle` mantiene las velas separadas cuando varios ventanillas comparten un conector.

Durante una larga historia, es más conveniente cargar primero las velas en un lote, y luego enviar solo los nuevos datos a través del dispatcher. No procese nuevamente la última vela histórica al pasar a la corriente.

## Órdenes y operaciones propias

Para mostrar marcadores, agregue los elementos devueltos por `CreateOrderElement()` y `CreateTradeElement()` al área de precios. En los manejadores `OrderReceived` y `OwnTradeReceived`, filtre los eventos por instrumento y cartera. Agregue órdenes al lote con `data.Group(order.Time).Add(orders, order)` y ejecuciones con `data.Group(trade.Trade.ServerTime).Add(trades, trade)`, donde `trade` es un [MyTrade](xref:StockSharp.BusinessEntities.MyTrade). Pase el lote al método `Draw` en el hilo de interfaz de usuario. Suscriba ambos manejadores cuando se cierre la ventana.

En WPF, un ejemplo de obtención de velas y trabajo con [Chart](xref:StockSharp.Xaml.Charting.Chart) se encuentra en `Samples/02_Candles/01_Realtime`.

[Áreas del gráfico y volumen](../charts.md) · [Barra de herramientas](candle_chart_panel.md) · [Volumen por precio](box_chart.md)
