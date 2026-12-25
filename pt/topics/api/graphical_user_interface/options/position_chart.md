# Gráfico de posições em opções

O `OptionPositionChart` no Avalonia mostra como uma métrica de posição selecionada muda em diferentes preços do ativo subjacente. O eixo horizontal representa o preço do ativo subjacente, e o eixo vertical representa o valor calculado. Duas linhas permitem comparar a avaliação atual com a avaliação na data de vencimento.

![Avaliação atual em azul e no vencimento em laranja para preços do ativo subjacente de 150 a 210](../../../../images/option-volatility-smile.png)

A tela de captura utiliza dados de exemplo. No valor `180`, a curva azul passa por `−4,5` e a curva laranja por `−8`. A legenda mostra os valores na borda direita do gráfico, onde o preço subjacente é `210`. Este exemplo plota valores pré-calculados. Para calculá-los para um portfólio, use um modelo de posição.

## Reproduzir o gráfico da captura de tela

Adicione um componente do namespace `StockSharp.Xaml.Charting.Specialized`. A propriedade `ShowExpiration` habilita a segunda linha.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

Para cada preço, preencha o `OptionPositionValuePoint`. No construtor, são passados o preço, o valor atual e o valor na data de vencimento. O método `SetValues` substitui os pontos anteriores e seleciona uma escala para o intervalo completo.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.Algo.Derivatives;
using StockSharp.Xaml.Charting.Specialized;

namespace Guide;

public partial class OptionView : UserControl
{
    public OptionView()
    {
        InitializeComponent();
        var points = new List<OptionPositionValuePoint>();

        for (decimal price = 150; price <= 210; price += 2)
        {
            var distance = price - 180m;
            var current = distance * distance / 26m - 4.5m;
            var atExpiry = Math.Abs(distance) - 8m;
            points.Add(new OptionPositionValuePoint(price, current, atExpiry));
        }

        PositionChart.SetValues(points);
    }

    public void ShowDelta(BasketBlackScholes model, decimal assetPrice,
        DateTime currentTimeUtc, DateTime expirationUtc)
    {
        PositionChart.Model = model;
        PositionChart.ChartParam = BlackScholesGreeks.Delta;
        PositionChart.Refresh(assetPrice, currentTimeUtc, expirationUtc);
    }
}
```

## Cálculo com um modelo de precificação

Para plotar o delta, passe um modelo de portfólio configurado [modelo de carteira de opções](xref:StockSharp.Algo.Derivatives.BasketBlackScholes), um preço de ativo positivo e dois timestamps UTC para `ShowDelta`. O instrumento subjacente deve ter um tamanho de tick positivo. O método `Refresh` utiliza esse incremento para plotar pontos entre 80% e 120% do preço fornecido. Sem um modelo, o método não recalcula os valores.

- `ChartParam` define o que exibir no eixo vertical. As opções disponíveis são premium, delta, gamma, theta, vega e rho. O cálculo da volatilidade exige premium, portanto o valor `IV` não está disponível aqui.
- `ShowSeparated = true` plota uma série separada para cada modelo em `Model.InnerModels`. Use `false` para exibir a posição combinada.
- Após mudanças no preço, nos parâmetros do modelo ou na composição da posição, chame `Refresh` novamente com os dados atualizados. Para marcar o preço em um gráfico já construído, use `UpdateAssetPriceAnnotation`.

Para WPF em `Samples/06_Strategies/09_LiveOptionsQuoting` são exibidos o [gráfico de posição](xref:StockSharp.Xaml.Charting.OptionPositionChart) e um gráfico separado de sorriso de volatilidade.

Veja também [cotação de volatilidade](../../options/volatility_trading.md).
