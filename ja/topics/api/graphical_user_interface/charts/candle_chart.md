# ローソク足チャート

Avalonia に `ChartPanel` を追加し、価格エリアを作成してローソク足の系列を関連付けます。描画データはストレージから読み込むか、コネクター経由で取得できます。どちらの場合もチャート上の各時刻にローソク足が一本ずつ対応します。

![AAPL の五分足、凡例、左側のツールバー](../../../../images/gui-chart-sample.png)

スクリーンショットでは、`m5` が5分間隔を示しています。凡例において、`O`、`H`、`L` および `C` は始値、高値、安値、終値を表します。`Vol` はその間隔における取引量を示します。パネルとサブスクリプションは同じ間隔を使用する必要があります。

## Avalonia のチャートパネル

StockSharp コンポーネントと[Avalonia テーマ](../themes_light_and_dark.md)を使用したプロジェクトにおいて、`CandleView.axaml`を作成してください。`x:Name`パラメータにより、ビューのコード内でパネルにアクセスできます。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## ローソク足と移動平均線

`CandleView.axaml.cs` で系列を一度だけ作成します。この例ではローソク足に期間 20 の単純移動平均（SMA）を重ねています。凡例のチェックを外すと SMA の線が非表示になります。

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

`OpenTime` に従って昇順で、1つの銘柄の完了したローソク足を `Append` に送信し、重複を排除する。過去データについては、完全なシーケンスを送信する。`Draw` の呼び出しにより、両方のシリーズが1回のバッチで更新される。最初のSMAポイントは20本のローソク足後に出現する。新しい計算を行うには、`ClearSeries` を呼び出して、以前の値が平均に影響しないようにする。

## ローソク足の購読

以下の例では既に接続されているコネクターを使用しています。サブスクリプションを作成する際は、銘柄およびUTC時間での期間の開始を指定してください。`To`が指定されていない場合、ソースが両方のモード（過去データと新しいローソク足）をサポートしている場合、サブスクリプションは過去データから新しいローソク足に遷移する可能性があります。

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

UIスレッド上で`CandleFeed`を作成し、ウィンドウのライフタイムに保持します。銘柄を切り替える際は、以前の`CandleFeed`を破棄し、シリーズをクリアして再びサブスクライブします。ウィンドウが閉じられた際には`Dispose`を呼び出します。`OnCandle`内でサブスクライブの確認を行うことで、複数のウィンドウが同じコネクターを共有する場合でもローソク足が分離されます。

長い歴史においては、まずローソク足を一括で読み込み、その後、ディスパッチャーを通じて新しいデータのみを渡すのが便利です。ストリームに切り替える際、最後の歴史データのローソク足を再処理しないでください。

## 注文と自分の約定

マーカーを表示するには、`CreateOrderElement()` および `CreateTradeElement()` によって返された要素を価格領域に追加します。`OrderReceived` および `OwnTradeReceived` ハンドラ内で、銘柄およびポータフォリオに基づいてイベントをフィルタリングします。注文は `data.Group(order.Time).Add(orders, order)` でバッチに、約定は `data.Group(trade.Trade.ServerTime).Add(trades, trade)` でバッチに追加します。ここで `trade` は [MyTrade](xref:StockSharp.BusinessEntities.MyTrade) です。バッチをUIスレッドで `Draw` に渡します。ウィンドウが閉じられた際に、両方のハンドラをアンサブスクライブします。

WPFにおいて、ローソク足を取得し[Chart](xref:StockSharp.Xaml.Charting.Chart)と相互作用する例は `Samples/02_Candles/01_Realtime` にあります。

[チャート領域と出来高](../charts.md) · [ツールバー](candle_chart_panel.md) · [価格別出来高](box_chart.md)
