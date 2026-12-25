# K线

在 Avalonia 中，添加一个 `ChartPanel`，创建一个价格区域，并将其与一根 K线系列关联。渲染数据可以来自一个仓库，也可以通过连接器获取。在两种情况下，一条 K线对应图表上的一个时间点。

![AAPL 五分钟 K 线、图例和左侧工具栏](../../../../images/gui-chart-sample.png)

在截图中，`m5` 表示五分钟间隔。在图例中，`O`、`H`、`L` 和 `C` 分别表示开盘价、最高价、最低价和收盘价。`Vol` 是该间隔的成交量。面板和订阅必须使用相同的间隔。

## Avalonia 图表面板

在包含 StockSharp 组件和 [Avalonia 主题](../themes_light_and_dark.md) 的项目中，创建 `CandleView.axaml`。`x:Name` 参数在视图代码中提供对面板的访问权限。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## K线与移动平均线

在 `CandleView.axaml.cs` 中创建该系列。本示例在K线上叠加了一个20周期的简单移动平均线。清除图例中的复选框以隐藏SMA线条。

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

按 `OpenTime` 递增顺序，将某一交易品种的已完成K线发送至 `Append`，且不重复。对于历史数据，发送完整序列。调用 `Draw` 将一次性更新两个系列。首个SMA点出现在第二十根K线之后。要进行新的计算，需调用 `ClearSeries` 以确保先前的值不会影响平均值。

## 订阅 K线

以下示例使用了一个已连接的连接器。创建订阅时，请指定交易品种和UTC时间周期的起始时间。如果没有指定`To`，订阅可能会从历史数据切换到新的K线，如果源支持这两种模式。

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

在UI线程上创建一个`CandleFeed`并将其持续保存至窗口的生命周期期间。切换交易品种时，销毁之前的`CandleFeed`，清空系列数据并重新订阅。当窗口关闭时调用`Dispose`。在`OnCandle`中检查订阅状态可确保多个共享连接器的窗口之间K线数据相互独立。

长期以来，更方便的做法是首先批量加载K线，然后仅将新数据通过分发器传递。切换到流时，不要重新处理最后的历史K线。

## 委托与我的成交

要显示标记，需将 `CreateOrderElement()` 和 `CreateTradeElement()` 返回的元素添加到价格区域中。在 `OrderReceived` 和 `OwnTradeReceived` 事件处理程序中，按交易品种和组合进行事件过滤。使用 `data.Group(order.Time).Add(orders, order)` 将订单加入批次，使用 `data.Group(trade.Trade.ServerTime).Add(trades, trade)` 将成交加入批次，其中 `trade` 是一个 [MyTrade](xref:StockSharp.BusinessEntities.MyTrade)。将批次传递给 UI 线程的 `Draw` 方法。当窗口关闭时，取消订阅这两个事件处理程序。

在 WPF 中，获取K线并处理[Chart](xref:StockSharp.Xaml.Charting.Chart)的示例位于 `Samples/02_Candles/01_Realtime`。

[K线区域和成交量](../charts.md) · [工具栏](candle_chart_panel.md) · [按价格分组的成交量](box_chart.md)
