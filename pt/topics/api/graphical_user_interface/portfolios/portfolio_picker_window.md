# Janela de seleção de portfólio

Em Avalonia, a janela `PortfolioPickerWindow` abre sobre a janela pai e retorna o [portfólio](xref:StockSharp.BusinessEntities.Portfolio) selecionado. O usuário pode comparar as quantidades iniciais, atuais e bloqueadas antes de confirmar a seleção.

![Seleção entre cinco carteiras por nome e saldos em dinheiro](../../../../images/gui-portfolio-picker-window.png)

Digite parte do nome no campo **Pesquisa**. Por exemplo, pesquisando por `Main` nos itens listados encontrará `Main Account`. O contador acima da tabela mostra quantas linhas passaram pelo filtro. Clique com o botão direito em uma linha ou selecione-a e clique em **OK**.

## Obter o portfólio selecionado no Avalonia

Passe os portfólios disponíveis para `SetPortfolios`. Se um portfólio já estiver selecionado no aplicativo, atribua-o a `SelectedPortfolio` após preencher a lista. A janela retorna o resultado via `ShowDialog<Portfolio>`. Se ocorrer cancelamento, o resultado é `null`, então a seleção anterior é preservada no exemplo.

```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Xaml;

namespace Guide;

public static class PortfolioSelection
{
    public static async Task<Portfolio> ChooseAsync(
        Window owner, IEnumerable<Portfolio> available, Portfolio current)
    {
        using var dialog = new PortfolioPickerWindow();
        dialog.SetPortfolios(available);
        dialog.SelectedPortfolio = current;

        var selected = await dialog.ShowDialog<Portfolio>(owner);
        return selected ?? current;
    }
}
```

Chame `await PortfolioSelection.ChooseAsync(this, portfolios, current)` do manipulador da janela pai. Ao abrir pela primeira vez sem um portfólio selecionado, é possível passar `null`. Nesse caso, após cancelamento, a seleção permanecerá vazia.

Para receber portfólios de um provedor, defina `PortfolioProvider`. Para gerenciar a lista manualmente, use `AddPortfolio`, `RemovePortfolio` e `ClearPortfolios`. Defina `PortfolioFilter` para fornecer o texto inicial de busca.

No WPF, o [selecionador de portfólio](xref:StockSharp.Xaml.PortfolioPickerWindow) indica confirmação com `DialogResult`. Leia `SelectedPortfolio` após o usuário confirmar a seleção.
