# ポートフォリオピッカーウィンドウ

Avalonia において、`PortfolioPickerWindow` は親ウィンドウの上に開き、選択された [ポートフォリオ](xref:StockSharp.BusinessEntities.Portfolio) を返します。ユーザーは選択前に初期値、現在値、およびブロッキングされた金額を比較できます。

![名前と資金残高を基に五つのポートフォリオから選択](../../../../images/gui-portfolio-picker-window.png)

**検索** フィールドに名前の一部を入力してください。例えば、リスト内の項目で `Main` を検索すると `Main Account` が見つかります。テーブルの上部にあるカウンターは、フィルタを通過した行の数を表示しています。行をダブルクリックするか、選択して **OK** をクリックしてください。

## Avalonia で選択したポートフォリオを取得する

`SetPortfolios` に利用可能なポートフォリオを渡します。アプリケーション内で既にポートフォリオが選択されている場合、リストを構成した後、`SelectedPortfolio` にそのポートフォリオを割り当てます。ウィンドウは結果を `ShowDialog<Portfolio>` で返します。キャンセルが発生した場合は結果は `null` となり、例では以前の選択が保持されます。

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

親ウィンドウのハンドラから `await PortfolioSelection.ChooseAsync(this, portfolios, current)` を呼び出してください。初めて開かれた場合に選択されていないポートフォリオがある場合は、`null` を渡すことができます。この場合、キャンセル後、選択は空のままになります。

提供元からポートフォリオを受け取るには `PortfolioProvider` を設定してください。手動でリストを管理するには `AddPortfolio`、`RemovePortfolio` および `ClearPortfolios` を使用してください。初期の検索文字を提供するには `PortfolioFilter` を設定してください。

WPFで、[ポートフォリオ選択画面](xref:StockSharp.Xaml.PortfolioPickerWindow)は`DialogResult`で確認を示します。ユーザーが選択を確認した後、`SelectedPortfolio`を読み取ります。
