# 銘柄の選択

コードで銘柄を検索し、1つ以上を選択できるようにするため、`SecurityPicker` を追加します。Avalonia では、このコンポーネントは検索バー、フィルター、および[銘柄テーブル](table.md)を組み合わせています。

![最終約定値と売買気配値が並ぶ株式一覧とその上の検索欄](../../../../images/gui-security-picker.png)

スクリーンショットでは**すべて**がタイプフィルターに表示されています。`AAPL`を入力し、結果で取引所を確認してください。異なる取引所に存在する銘柄は同じシンボルを共有できます。取引所をフィルタリングするには、`ShowBoardFilter`を有効にして`BoardFilter`を設定してください。

## 行の単一選択

`None` モードでは、複数選択が無効です。ユーザーは依然として1つの銘柄を選択できます。`ShowCommonStatColumns` パラメータは、最後の取引および最良取引の列も表示します。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.InstrumentPicker">
    <DockPanel>
        <TextBlock x:Name="CurrentCode" DockPanel.Dock="Bottom" />
        <ui:SecurityPicker x:Name="Picker" SelectionMode="None"
                           ShowTypeFilter="True" ShowCommonStatColumns="True" />
    </DockPanel>
</UserControl>
```

1つの`SetSecurities`呼び出しで準備リストを渡します。ユーザーが行を選択したとき、`SecuritySelected`ハンドラがテーブルの下に識別子を表示します。選択が削除されたとき、ラベルをクリアします。

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentPicker : UserControl, IDisposable
{
    public InstrumentPicker()
    {
        InitializeComponent();
        Picker.SecuritySelected += OnSelected;
    }

    public Security Selected => Picker.SelectedSecurity;

    public void LoadInstruments(IEnumerable<Security> instruments)
        => Picker.SetSecurities(instruments);

    private void OnSelected(Security instrument)
        => CurrentCode.Text = instrument?.Id ?? string.Empty;

    public void Dispose()
    {
        Picker.SecuritySelected -= OnSelected;
        Picker.Dispose();
    }
}
```

ビューを永続的に閉じた場合、`Dispose` を呼び出してください。現在の選択を取得するには `Picker.SelectedSecurity` を読み取ります。コードでプロパティを割り当てると、ユーザーによる選択に対するハンドラがスキップされる可能性があります。

## リストの検索と更新

- `SearchText` は検索クエリを設定し、`SecurityTypeFilter` は銘柄の種類を設定する。`FilteredSecurities` には、両方のフィルタに一致する行が含まれる。
- 複数の行を選択するには、`SelectionMode="Row"` を設定し、`SelectedSecurities` を読み取る。複数のセルを選択する機能は `Cell` モードで利用可能。
- `AddSecurity` および `RemoveSecurity` は、銘柄リストを個々に変更します。特定の銘柄を結果から除外するには、`ExcludeSecurities` を使用します。
- アプリケーションが参照データを管理している場合、`SecurityProvider` を割り当てることができます。市場価格は別途 `MarketDataProvider` によって処理されます。アプリケーションが既に受信したデータを表示するには `ProcessLevel1` を使用します。
- `ShowCommonOptionColumns` は、ストライクとボラティリティを含むオプションフィールドを表示します。ネストされたテーブルにアクセスするには `UnderlyingGrid` を使用します。

WPFの場合、[SecurityPicker](xref:StockSharp.Xaml.SecurityPicker)に銘柄を読み込む例は `Samples/01_Basic/01_ConnectAndDownloadInstruments` にあります。
