# Gráfico de caixas

No modo `BoxVolume` cada vela aparece como uma coluna de células. Cada célula mostra o volume negociado em um preço específico durante o intervalo. Isso permite que você veja quais preços contribuíram para o volume total mostrado no histograma abaixo de um gráfico padrão.

![Volume por preço em velas de cinco minutos com os máximos em azul](../../../../images/gui-box-chart.png)

Na vela das 14:15, a célula azul marca o volume máximo em um único nível de preço, 628. O perfil à esquerda das colunas mostra como o volume é distribuído por preço ao longo de várias velas.

## Ativar o modo Box no Avalonia

Abra o menu de exibição de preços na parte superior da barra lateral esquerda e selecione o gráfico de caixas. No código, adicione uma série de vela antes de definir `ChartPanel.SelectedCandleStyle`. Essa configuração afeta todas as séries de velas no painel. Para alterar apenas uma série, use `IChartCandleElement.DrawStyle`.

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class BoxChartExample
{
    public static void Configure(ChartPanel panel, IChartCandleElement candles)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.BoxVolume;
        panel.Chart.VisibleCandleCount = 12;
        candles.ShowHorizontalVolumes = true;
        candles.LocalHorizontalVolumes = true;
    }
}
```

As configurações `FontColor` e `MaxVolumeColor` definem a cor das etiquetas e a destaque do volume máximo. Os valores `Timeframe2Multiplier` e `Timeframe3Multiplier` especificam o tamanho dos grupos em relação ao timeframe original. Por exemplo, um multiplicador de `3` para velas de cinco minutos corresponde a um grupo de 15 minutos. As cores dos grupos são definidas por meio de `Timeframe2Color`, `Timeframe2FrameColor` e `Timeframe3Color`.

Com `ShowHorizontalVolumes` habilitado, ative `LocalHorizontalVolumes` para calcular o perfil lateral a partir apenas das velas visíveis. Desative a última configuração para incluir todas as velas carregadas.

## Dados necessários

O gráfico lê [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels). Cada nível possui um preço `Price`, volume total `TotalVolume`, e volumes de compra e venda `BuyVolume` e `SellVolume`. Por exemplo, se as ordens iniciadas por compradores resultaram em 400 unidades e as ordens iniciadas por vendedores resultaram em 228 unidades, o volume total do nível equivale a 628.

Ao construir velas a partir de negociações, defina `subscription.MarketData.IsCalcVolumeProfile = true` **antes** de chamar `Subscribe`. Se a fonte fornece velas prontas, verifique se ela preenche `PriceLevels`. Preços OHLC e volume total sozinhos não são suficientes para reconstruir o perfil de volume da vela.

Se a etiqueta "sem dados" estiver visível, verifique primeiro os níveis de velas de entrada. Se as células estiverem presentes mas os números não se encaixarem, aumente a escala ou diminua `VisibleCandleCount`.

Veja também [transmissão de vela para o gráfico](candle_chart.md) e [representação agrupada](cluster_chart.md).
