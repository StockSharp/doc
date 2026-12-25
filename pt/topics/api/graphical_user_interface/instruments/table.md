# Tabela de instrumentos

O componente `SecurityGrid` no Avalonia exibe instrumentos e os dados de mercado mais recentes no Nível 1. Em uma linha, é possível ver o código, a bolsa, o preço da última negociação e os preços de oferta e demanda melhores.

![Tabela do seletor de instrumentos com preços e volumes das melhores ofertas de compra e venda](../../../../images/gui-security-picker.png)

Na imagem, a tabela é parte do [SecurityPicker](picker.md). A busca e a lista de tipos acima da tabela pertencem ao painel de seleção. Se o aplicativo já selecionou os instrumentos necessários, inclua apenas `SecurityGrid`.

## Preencher a tabela

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Cotacoes" />
</UserControl>
```

Preencha primeiro `Securities` e exiba as colunas desejadas usando suas chaves fixas. As chaves são as mesmas em todos os idiomas da interface. A lista de instrumentos basta para exibir os dados cadastrais. Preços e volumes chegam separadamente.

```cs
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public partial class QuotesView : UserControl
{
    public QuotesView()
    {
        InitializeComponent();
        foreach (var key in new[] { "LastTradePrice", "BestBidPrice",
            "BestBidVolume", "BestAskPrice", "BestAskVolume", "Volume" })
            Cotacoes.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Cotacoes.Securities.Clear();
        Cotacoes.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Cotacoes.ProcessLevel1(changes);
}
```

Chame `LoadInstruments` na thread da interface. No `UpdateQuotes`, passe as mudanças de cotação agrupadas por instrumento da tabela. Por exemplo, `Level1Fields.LastTradePrice` atualizará o preço da última negociação, e `Level1Fields.BestBidVolume` atualizará o volume na melhor oferta.

## Dados do conector

Se a aplicação recebe cotações através do [Conector](xref:StockSharp.Algo.Connector), pode atribuí-las à propriedade `Cotacoes.MarketDataProvider` em vez de chamar manualmente `ProcessLevel1`. A tabela lê os valores disponíveis e acompanha suas mudanças. A aplicação se inscreve nos dados de mercado.

Se o código e a bolsa estão preenchidos mas os preços estão faltando, verifique a assinatura especificamente para essa bolsa, garantindo a recepção dos campos Level 1 relevantes e a visibilidade das colunas correspondentes. Por exemplo, `Cotacoes.HideColumn("Volume")` oculta o volume total enquanto preserva os volumes das melhores ofertas. A linha atual é acessível via `SelectedSecurity`, e todas as linhas selecionadas via `SelectedSecurities`.
