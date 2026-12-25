# Gráfico de clusters

O modo `ClusterProfile` exibe o perfil de volume dentro de cada vela. Quanto mais amplo o band, maior o volume de negociações em um determinado nível de preço. Ao analisar as posições dos band mais amplos em velas adjacentes, é possível acompanhar como o preço do volume máximo mudou.

![Perfis de velas de cinco minutos com contorno azul no nível de maior volume](../../../../images/gui-cluster-chart.png)

A linha azul de contorno marca o nível de preço de maior volume em cada vela. Na coluna 14:15, ela envolve o valor 628. O [Diagrama de caixa](box_chart.md) destaca o mesmo nível com uma preenchimento sólido. Ambas as visualizações utilizam os mesmos dados.

## Mudar para clusters no Avalonia

Escolha a visualização de cluster na parte superior da barra lateral esquerda. No código, defina `SelectedCandleStyle` após adicionar a série de velas. A tela de exemplo mostra 12 velas para que os números sejam fáceis de ler.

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

Para alterar apenas uma das várias séries no painel, defina seu `DrawStyle = ChartCandleDrawStyles.ClusterProfile`. Personalize a aparência no [IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement).

| Propriedade | O que muda |
|---|---|
| `ClusterLineColor` | Cor da linha do limite do cluster |
| `ClusterTextColor` | Cor da etiqueta de volume |
| `ClusterColor` | Cor da parte neutra do perfil |
| `ClusterMaxColor` | Destacar o nível com maior volume |

## Verificar os dados de entrada

Cada vela precisa de [níveis de preço](xref:StockSharp.Messages.CandleMessage.PriceLevels). Passe a mensagem da vela com seus níveis para o gráfico. Preços e volume total para o intervalo sozinhos não fornecem informações suficientes para desenhar as faixas.

Para ver a distribuição por direção, verifique o `BuyVolume` e o `SellVolume` em cada nível. Se a fonte fornecer apenas o volume total, impossível dividir esse volume em compras e vendas.

[Como solicitar volume por níveis](box_chart.md) · [Como adicionar uma série de velas](candle_chart.md)
