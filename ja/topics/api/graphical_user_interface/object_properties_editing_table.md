# オブジェクトプロパティ編集テーブル

`PropertyGridEx` は Avalonia で、`SelectedObject` に渡されたオブジェクトのプロパティに基づいてテーブルを構築します。左側にはプロパティ名、右側には値の編集欄があります。編集欄の種類はプロパティの型によって異なります。たとえば、取引所の場合はリストから値を選択でき、価格タックの場合は数値を入力できます。

![検索欄、基本とデリバティブのグループがある AAPL の詳細プロパティ一覧](../../../images/gui-property-data-grid.png)

スクリーンショットでは拡張モードが開かれています。**基本設定**をクリックしてよく使う項目を表示します。テーブルの上部にあるリンクは、切り替え可能なモードを示しています。**外部ID**を展開して、異なるシステムにおける銘柄コードを確認できます。

## 銘柄のプロパティを表示する

ビューのマーカップにテーブルを追加します。例では、選択されたプロパティの検索および説明が明示的に含まれています。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

アプリケーションの参照リストから銘柄を渡します。スクリーンに表示されるレイアウトを確認するには、オブジェクトを割り当てた**後**に高度モードに切り替えてください。オブジェクトを切り替えると、テーブルがオブジェクトが基本的なプロパティを持っているかどうかを再評価します。

```cs
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentProperties : UserControl
{
    public InstrumentProperties()
    {
        InitializeComponent();
        Properties.PropertyValueChanged += (_, _) => IsModified = true;
    }

    public bool IsModified { get; private set; }
    public bool CanSave => IsModified && !Properties.HasValidationErrors;

    public void ShowInstrument(Security instrument)
    {
        Properties.SelectedObject = instrument;
        Properties.IsBasicMode = false;
        IsModified = false;
    }
}
```

例での `IsModified` は変更を追跡しています。テーブルは渡されたインスタンスを直接編集します。ダイアログが **キャンセル** ボタンを必要とする場合、テーブルにワークコピーを渡し、確認後に変更を元のオブジェクトにのみ転送してください。

## フィールドとエディターの選択

- `UseBasicSettings` は属性に応じてモードを自動選択します。常にすべての項目を表示する場合は `false` に設定します。基本プロパティの指定方法は[両モードを使う例](editors/basic_adv_properties_panel.md)をご覧ください。
- `HiddenProperties` は指定されたプロパティを除外し、`IsReadOnly` は編集を防ぎます。`SearchText` は検索文字列をプログラムで設定します。
- `SecurityProvider`、`ExchangeInfoProvider` および `PortfolioProvider` は、銘柄、取引所の参照データ、およびポートフォリオのソースを定義しています。既成のポートフォリオセットを使用する場合は、`Portfolios` を利用できます。
- 組み込みのエディタは、[銘柄](xref:StockSharp.BusinessEntities.Security)、[ポートフォリオ](xref:StockSharp.BusinessEntities.Portfolio)、[取引所](xref:StockSharp.BusinessEntities.ExchangeBoard)、[単位](xref:StockSharp.Messages.Unit)、列挙型、日付、および時間区間と連携します。カスタムエディタは `EditorProviders` で接続できます。
- 追加の検証のために `ValueValidator` を設定してください。`HasValidationErrors` がコマンドの有効性に影響を与える場合、`ValidationChanged` にサブスクライブしてください。

WPF ウィンドウで [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) を使用する例は `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml` にあります。
