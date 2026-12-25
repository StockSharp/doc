# Gráfico de velas

Em Avalonia, adicione um `ChartPanel`, crie uma área de preço e associe uma série de velas a ela. Os dados para renderização podem ser lidos de um repositório ou obtidos via um conector. Nos dois casos, uma vela corresponde a um marcador de tempo no gráfico.

![Velas de cinco minutos da AAPL com legenda e barra de ferramentas à esquerda](../../../../images/gui-chart-sample.png)

Na imagem, `m5` indica um intervalo de cinco minutos. Na legenda, `O`, `H`, `L` e `C` mostram a abertura, o máximo, o mínimo e o fechamento. `Vol` é o volume para esse intervalo. O painel e a assinatura devem usar o mesmo intervalo.

## Painel do gráfico no Avalonia

No projeto com componentes do StockSharp e [tema Avalonia](../themes_light_and_dark.md), crie `CandleView.axaml`. O parâmetro `x:Name` fornece acesso ao painel no código da vista.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Controls"
             x:Class="Guide.CandleView">
    <charts:ChartPanel x:Name="PricePanel" />
</UserControl>
```

## Velas e média móvel

Crie a série uma vez em `CandleView.axaml.cs`. Este exemplo superpõe uma média móvel simples de 20 períodos nas velas. Desmarque a caixa de seleção na legenda para ocultar a linha da SMA.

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

Envie as velas completas de um instrumento em ordem crescente de `OpenTime` para `Append`, sem duplicatas. Para a história, envie a sequência completa. Uma chamada a `Draw` atualizará ambas as séries em uma única batch. O primeiro ponto do SMA aparece após vinte velas. Para realizar um novo cálculo, chame `ClearSeries` para garantir que os valores anteriores não afetem a média.

## Assinar dados de velas

O exemplo a seguir utiliza um conector já conectado. Ao criar uma assinatura, especifique o instrumento e o início do período em UTC. Sem `To`, a assinatura pode passar de histórico para novas velas se a fonte suportar ambos os modos.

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

Crie um `CandleFeed` na thread da interface e mantenha-o pelo tempo de vida da janela. Ao alternar de instrumento, descarte o anterior `CandleFeed`, limpe a série e inscreva-se novamente. Chame `Dispose` quando a janela for fechada. Verificar a inscrição em `OnCandle` mantém as velas separadas quando várias janelas compartilham um conector.

Durante uma longa história, é mais conveniente carregar as velas em um único lote, e depois passar apenas os novos dados pelo dispatcher. Não reprocessar a última vela histórica ao mudar para o fluxo.

## Ordens e negócios próprios

Para exibir marcadores, adicione os elementos retornados por `CreateOrderElement()` e `CreateTradeElement()` à área de preço. Nos manipuladores `OrderReceived` e `OwnTradeReceived`, filtre os eventos por instrumento e por portfólio. Adicione as ordens ao lote com `data.Group(order.Time).Add(orders, order)` e as execuções com `data.Group(trade.Trade.ServerTime).Add(trades, trade)`, onde `trade` é um [MyTrade](xref:StockSharp.BusinessEntities.MyTrade). Passe o lote para `Draw` na thread da interface. Desinscreva ambos os manipuladores quando a janela for fechada.

No WPF, um exemplo de obtenção de velas e trabalho com [Gráfico](xref:StockSharp.Xaml.Charting.Chart) encontra-se em `Samples/02_Candles/01_Realtime`.

[Áreas do gráfico e volume](../charts.md) · [Barra de ferramentas](candle_chart_panel.md) · [Volume por preço](box_chart.md)
