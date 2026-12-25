# Gráficos

Use `StockSharp.Xaml.Charting.Controls.ChartPanel` para exibir velas, indicadores e ferramentas de desenho em um aplicativo de desktop Avalonia. O painel combina um gráfico com uma barra lateral vertical à esquerda. Para trabalhar com áreas de gráfico e séries no código, use a interface [IChart](xref:StockSharp.Charting.IChart).

![Velas de cinco minutos da AAPL e SMA 20 acima, volume abaixo](../../../images/gui-chart-elements.png)

A tela de captura mostra três séries em duas áreas do gráfico. Preço e a média móvel compartilham uma escala. O volume utiliza unidades diferentes, por isso tem uma área separada e uma escala vertical. Arraste o divisor entre as áreas para redimensioná-las. Use a caixa de seleção na legenda para exibir ou ocultar uma série.

## Escolher a visualização

| Tarefa | O que usar |
|---|---|
| Mostrar os preços de abertura, máxima, mínima e fechamento do intervalo | [Gráfico de velas](charts/candle_chart.md) |
| Superpor um indicador, adicionar uma área ou modificar a forma como os preços aparecem | [Panel de gráfico](charts/candle_chart_panel.md) |
| Destaque uma faixa ou desenhe uma linha de tendência | [Anotações](charts/annotations.md) |
| Leia o volume em cada nível de preço dentro de uma vela | [Gráfico de caixas](charts/box_chart.md) |
| Comparar a distribuição do volume por preço em velas adjacentes | [Clusters](charts/cluster_chart.md) |
| Acompanhar a evolução do resultado da estratégia | [Curva de capital](charts/equity_curve_chart.md) |
| Compareva o valor de uma posição de opções em preços diferentes do ativo subjacente | [Gráfico de posição](options/position_chart.md) |

## Áreas e séries

Um [IChartArea](xref:StockSharp.Charting.IChartArea) define uma região do gráfico e seus eixos. Um [IChartElement](xref:StockSharp.Charting.IChartElement) determina como exibir uma série. Chame `CreateArea` para criar a área, `AddArea` para adicioná-la ao gráfico e `AddElement` para anexar cada elemento.

Para exibir o volume abaixo de uma área de preço existente, atribua ao mesmo `GroupId` às duas áreas. Utilize um elemento de linha com o estilo `Histogram` para o volume.

```cs
using Ecng.Drawing;
using StockSharp.Charting;

namespace Guide;

public static class VolumeSeries
{
    public static IChartLineElement Add(IChart chart, IChartArea priceArea)
    {
        priceArea.GroupId = "instrument";
        priceArea.Height = 3;

        var area = chart.CreateArea();
        area.GroupId = priceArea.GroupId;
        area.Height = 1;
        area.Title = "Volume negociado";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "Volume negociado";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

Crie as áreas e elementos uma vez. Para cada nova vela, chame `chart.CreateData()` para criar um lote. Adicione a vela e o valor `(double)candle.TotalVolume` para o elemento `volume` ao mesmo grupo, `data.Group(candle.OpenTime)`. Passe o lote para `chart.Draw(data)`. Para dados históricos, é possível incluir vários grupos em um único lote. Cada barra de volume alinhar-se-á com sua vela.

## Personalizar a exibição

- `ShowLegend` controla a legenda. `CrossHair` habilita o cruzamento e `CrossHairAxisLabels` exibe suas coordenadas nos eixos.
- `IsAutoScroll` rola a janela conforme novos dados. `IsAutoRange` controla a seleção automática do intervalo ao longo do eixo temporal. Para visualizar a história já carregada, é possível desativar o rolagem automática.
- `ShowOverview` exibe a faixa de visão geral. Está desligado na tela de captura.
- `Reset` recebe uma coleção de elementos cujos dados precisam ser apagados. Ao alternar de instrumento, apague as séries associadas e redefina o estado dos indicadores calculados.

Veja `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs` para um exemplo de configuração de eixos, indicadores, ordens e negociações. O WPF fornece [Chart](xref:StockSharp.Xaml.Charting.Chart) e [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel). Para aplicações web, veja [gráficos em JavaScript](../javascript_ui/charts.md).
