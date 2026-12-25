# Portfolio picker window

In Avalonia, the `PortfolioPickerWindow` opens over the parent window and returns the selected [portfolio](xref:StockSharp.BusinessEntities.Portfolio). The user can compare the initial, current, and blocked amounts before confirming the selection.

![Choosing among five portfolios by name and cash balances](../../../../images/gui-portfolio-picker-window.png)

Enter part of the name in the **Search** field. For example, searching for `Main` in the listed items will find `Main Account`. The counter above the table shows how many rows passed the filter. Double-click a row or select it and click **OK**.

## Get the selected portfolio in Avalonia

Pass available portfolios to `SetPortfolios`. If a portfolio is already selected in the application, assign it to `SelectedPortfolio` after populating the list. The window returns the result via `ShowDialog<Portfolio>`. If cancellation occurs, the result is `null`, so the previous selection is preserved in the example.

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

Call `await PortfolioSelection.ChooseAsync(this, portfolios, current)` from the parent window's handler. When opening for the first time without a selected portfolio, you can pass `null`. In this case, after cancellation the selection will remain empty.

To receive portfolios from a provider, set `PortfolioProvider`. To manage the list manually, use `AddPortfolio`, `RemovePortfolio` and `ClearPortfolios`. Set `PortfolioFilter` to supply the initial search text.

In WPF, the [portfolio picker](xref:StockSharp.Xaml.PortfolioPickerWindow) indicates confirmation with `DialogResult`. Read `SelectedPortfolio` after the user confirms the selection.
