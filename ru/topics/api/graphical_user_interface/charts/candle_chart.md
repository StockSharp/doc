# Свечной график

В Avalonia добавьте `ChartPanel`, создайте область цены и привяжите к ней свечную серию. Данные для отрисовки можно прочитать из хранилища или получать через коннектор. В обоих случаях одна свеча соответствует одной отметке времени на графике.

![Пятиминутные свечи AAPL с легендой и панелью инструментов слева](../../../../images/gui-chart-sample.png)

На снимке `m5` означает пятиминутный интервал. В легенде `O`, `H`, `L` и `C` — цены открытия, максимума, минимума и закрытия, а `Vol` — объём за интервал. Интервал в панели и интервал в подписке должны совпадать.

## Панель в Avalonia

В проекте с подключёнными компонентами StockSharp и [темой Avalonia](../themes_light_and_dark.md) создайте `CandleView.axaml`. Параметр `x:Name` даёт доступ к панели в коде представления.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## Свечи и скользящая средняя

В `CandleView.axaml.cs` создайте серии один раз. В примере к свечам добавлена простая скользящая средняя за 20 интервалов. Чтобы убрать линию SMA, снимите флажок в легенде.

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

Передавайте в `Append` завершённые свечи одного инструмента в порядке возрастания `OpenTime`, без повторов. Для истории передайте последовательность целиком. Вызов `Draw` обновит обе серии одним пакетом. Первая точка SMA появится после двадцатой свечи. Для нового расчёта вызовите `ClearSeries`, чтобы предыдущие значения не повлияли на среднюю.

## Подписка на свечи

Следующий пример использует уже подключённый коннектор. При создании подписки укажите инструмент и начало периода в UTC. Без `To` подписка может перейти от истории к новым свечам, если источник поддерживает оба режима.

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

Создайте `CandleFeed` в потоке интерфейса и храните его, пока окно открыто. При смене инструмента освободите прежний `CandleFeed`, очистите серии и создайте новую подписку. При закрытии окна вызовите `Dispose`. Проверка подписки в `OnCandle` не позволит смешать свечи из разных окон одного коннектора.

Для большой истории удобнее сначала загрузить свечи одним пакетом, а затем передавать через диспетчер только новые данные. Не обрабатывайте последнюю историческую свечу повторно при переходе к потоку.

## Заявки и собственные сделки

Для маркеров добавьте к области цены результаты `CreateOrderElement()` и `CreateTradeElement()`. В обработчиках `OrderReceived` и `OwnTradeReceived` отберите события нужного инструмента и портфеля. Для заявки добавьте в пакет `data.Group(order.Time).Add(orders, order)`, для собственного исполнения — `data.Group(trade.Trade.ServerTime).Add(trades, trade)`, где `trade` имеет тип [MyTrade](xref:StockSharp.BusinessEntities.MyTrade). Передайте пакет в `Draw` в потоке интерфейса. При закрытии окна снимите и эти обработчики.

В WPF пример получения свечей и работы с [Chart](xref:StockSharp.Xaml.Charting.Chart) находится в `Samples/02_Candles/01_Realtime`.

[Области графика и объём](../charts.md) · [Панель инструментов](candle_chart_panel.md) · [Объём по ценам](box_chart.md)
