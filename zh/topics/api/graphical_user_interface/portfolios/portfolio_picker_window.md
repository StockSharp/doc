# 投资组合选择窗口

在 Avalonia 中，`PortfolioPickerWindow` 会覆盖父窗口并返回所选的[投资组合](xref:StockSharp.BusinessEntities.Portfolio)。用户可以在确认选择前比较初始金额、当前金额和被阻止的金额。

![按名称和资金余额从五个投资组合中选择](../../../../images/gui-portfolio-picker-window.png)

在 **搜索** 字段中输入部分名称。例如，在列表项中搜索 `Main` 将找到 `Main Account`。表格上方的计数器显示通过过滤的行数。双击一行或选择后点击 **好的**。

## 在 Avalonia 中获取所选投资组合

将可用的组合传递给 `SetPortfolios`。如果应用程序中已选择某个组合，则在填充列表后将其分配给 `SelectedPortfolio`。窗口通过 `ShowDialog<Portfolio>` 返回结果。如果发生取消操作，结果为 `null`，因此示例中保留之前的选中状态。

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

从父窗口的处理程序中调用 `await PortfolioSelection.ChooseAsync(this, portfolios, current)`。首次打开且未选择任何投资组合时，可以传递 `null`。在这种情况下，取消选择后，选择将保持为空。

要从提供商接收组合，请设置 `PortfolioProvider`。要手动管理列表，请使用 `AddPortfolio`、`RemovePortfolio` 和 `ClearPortfolios`。设置 `PortfolioFilter` 以提供初始搜索文本。

在 WPF 中，[投资组合选择器](xref:StockSharp.Xaml.PortfolioPickerWindow) 通过 `DialogResult` 表示确认。用户确认选择后，读取 `SelectedPortfolio`。
