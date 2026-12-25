# Candle Chart

In Avalonia, add a `ChartPanel`, create a price area, and attach a candlestick series to it. Data for rendering can be read from a repository or obtained via a connector. In both cases, one candle corresponds to one time mark on the chart.

![Five-minute AAPL candles with a legend and the toolbar on the left](../../../../images/gui-chart-sample.png)

In the screenshot, `m5` indicates a five-minute interval. In the legend, `O`, `H`, `L` and `C` show the open, high, low and close. `Vol` is the volume for that interval. The panel and the subscription must use the same interval.

## The chart panel in Avalonia

In the project with StockSharp components and [Avalonia theme](../themes_light_and_dark.md), create `CandleView.axaml`. The `x:Name` parameter provides access to the panel in the view code.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## Candles and a moving average

Create the series once in `CandleView.axaml.cs`. This example overlays a 20-period simple moving average on the candles. Clear the checkbox in the legend to hide the SMA line.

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

Send completed candles of one instrument in ascending order of `OpenTime` to `Append`, without duplicates. For history, send the complete sequence. A call to `Draw` will update both series in a single batch. The first SMA point appears after twenty candles. To perform a new calculation, call `ClearSeries` to ensure previous values do not affect the average.

## Subscribe to candles

The following example uses an already connected connector. When creating a subscription, specify the instrument and the start of the period in UTC. Without `To`, the subscription may transition from history to new candles if the source supports both modes.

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

Create a `CandleFeed` on the UI thread and keep it for the lifetime of the window. When switching instruments, dispose of the previous `CandleFeed`, clear the series and subscribe again. Call `Dispose` when the window closes. Checking the subscription in `OnCandle` keeps candles separate when several windows share a connector.

For a long history, it's more convenient to first load candles in one batch, and then pass only new data through the dispatcher. Do not reprocess the last historical candle when switching to the stream.

## Orders and own trades

To display markers, add the elements returned by `CreateOrderElement()` and `CreateTradeElement()` to the price area. In the `OrderReceived` and `OwnTradeReceived` handlers, filter events by instrument and portfolio. Add orders to the batch with `data.Group(order.Time).Add(orders, order)` and fills with `data.Group(trade.Trade.ServerTime).Add(trades, trade)`, where `trade` is a [MyTrade](xref:StockSharp.BusinessEntities.MyTrade). Pass the batch to `Draw` on the UI thread. Unsubscribe both handlers when the window closes.

In WPF, an example of obtaining candles and working with [Chart](xref:StockSharp.Xaml.Charting.Chart) is located in `Samples/02_Candles/01_Realtime`.

[Chart areas and volume](../charts.md) · [Toolbar](candle_chart_panel.md) · [Volume by price](box_chart.md)
