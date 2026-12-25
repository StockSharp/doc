# Kerzendiagramm

Fügen Sie in Avalonia ein `ChartPanel` hinzu, erstellen Sie einen Kursbereich und weisen Sie ihm eine Kerzenreihe zu. Die Daten können aus einem Speicher oder über einen Konnektor stammen. In beiden Fällen entspricht jede Kerze einem Zeitpunkt im Diagramm.

![Fünf-Minuten-Kerzen für AAPL mit Legende und Werkzeugleiste links](../../../../images/gui-chart-sample.png)

In dem Screenshot zeigt `m5` einen Zeitraum von fünf Minuten an. In der Legende stehen `O`, `H`, `L` und `C` für Offen, Hoch, Tief und Schluss. `Vol` ist das Volumen für diesen Zeitraum. Panel und Abonnement müssen den gleichen Zeitraum verwenden.

## Diagrammbereich in Avalonia

Im Projekt mit StockSharp-Komponenten und [Avalonia-Thema](../themes_light_and_dark.md) erstellen Sie `CandleView.axaml`. Der Parameter `x:Name` ermöglicht den Zugriff auf das Panel im View-Code.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## Kerzen und gleitender Durchschnitt

Erstellen Sie die Serie einmal in `CandleView.axaml.cs`. Dieses Beispiel überlagert eine 20-periodige einfache gleitende Mittelwertlinie auf die Kerzen. Deaktivieren Sie das Kontrollkästchen in der Legende, um die SMA-Linie zu verbergen.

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

Geben Sie die abgeschlossenen Kerzen eines Instruments in aufsteigender Reihenfolge nach `OpenTime` an `Append` weiter, ohne Doppelungen. Für die Historie werden die vollständige Folge übermittelt. Ein Aufruf von `Draw` aktualisiert beide Serien in einem einzigen Batch. Der erste SMA-Punkt erscheint nach zwanzig Kerzen. Um eine neue Berechnung durchzuführen, rufen Sie `ClearSeries` auf, um frühere Werte zu entfernen, die die Berechnung des Mittelwerts beeinflussen könnten.

## Kerzen abonnieren

Im folgenden Beispiel wird ein bereits verbundener Connector verwendet. Bei der Erstellung einer Abonnementangabe werden das Instrument und der Beginn der Periode in UTC angegeben. Ohne `To` kann das Abonnement von der Historie auf neue Kerzen wechseln, wenn die Quelle beide Modi unterstützt.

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

Erstellen Sie einen `CandleFeed` auf der Benutzeroberflächen-Thread und behalten Sie ihn für die gesamte Lebensdauer des Fensters. Bei Wechseln der Instrumente entfernen Sie den vorherigen `CandleFeed`, leeren die Serie und abonnieren erneut. Rufen Sie `Dispose` auf, wenn das Fenster geschlossen wird. Die Prüfung der Abonnementstatus in `OnCandle` sorgt dafür, dass die Kerzen getrennt bleiben, wenn mehrere Fenster einen Connector teilen.

Für eine lange Geschichte ist es bequemer, zuerst die Kerzen in einem Batch zu laden und dann nur die neuen Daten über den Dispatcher zu leiten. Verarbeiten Sie die letzte historische Kerze nicht erneut, wenn auf den Stream umgeschaltet wird.

## Orders und eigene Trades

Um Markierungen anzuzeigen, fügen Sie die durch `CreateOrderElement()` und `CreateTradeElement()` zurückgegebenen Elemente zur Preisskala hinzu. In den Handler-Methoden `OrderReceived` und `OwnTradeReceived` filtern Sie die Ereignisse nach Instrument und Portfolio. Fügen Sie Orders zum Batch mit `data.Group(order.Time).Add(orders, order)` und Ausführungen mit `data.Group(trade.Trade.ServerTime).Add(trades, trade)` hinzu, wobei `trade` ein [MyTrade](xref:StockSharp.BusinessEntities.MyTrade) ist. Übergeben Sie den Batch an `Draw` auf der Benutzeroberflächen-Thread. Abonnieren Sie beide Handler auf dem Fenster schließt.

In WPF befindet sich ein Beispiel zur Erhaltung von Kerzen und zum Arbeiten mit [Chart](xref:StockSharp.Xaml.Charting.Chart) im `Samples/02_Candles/01_Realtime`.

[Bereiche des Diagramms und Volumen](../charts.md) · [Leerlauf](candle_chart_panel.md) · [Volumen pro Preis](box_chart.md)
