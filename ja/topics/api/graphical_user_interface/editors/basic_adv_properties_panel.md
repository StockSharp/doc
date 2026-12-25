# 基本プロパティと詳細プロパティ

Avalonia において、`BasicAdvPropertiesPanel` はコンパクトなフォームから始め、必要に応じて同じオブジェクトのすべてのプロパティを表示できます。ビューの切り替えは、そのオブジェクトの編集内容を保持します。

スクリーンショットは、基本モードでのAAPLの表示です。フォームにはシンボル、取引所、ティックサイズ、ボリュームステップが含まれています。一部のフィールドは空です。どのフィールドが基本モードで表示されるかは、必須かどうかにかかわらず、ユーザーが独立して選択できます。

![AAPL の基本設定で価格刻みが 0.01、数量単位が 1](../../../../images/gui-basic-advanced-properties-basic.png)

**詳細設定**を有効にします。これにより、会社名と通貨が表示され、**外部ID**グループを展開できます。コンパクトビューに戻すには、スイッチを無効にします。

![検索欄と Bloomberg、ISIN などの識別子を含む詳細設定](../../../../images/gui-basic-advanced-properties-advanced.png)

## 基本モードで表示する項目の選択

`[BasicSetting]`属性（`Ecng.ComponentModel`）でよく使われるプロパティをマークする。パネルは`StockSharp.Xaml.PropertyGrid`からの`[BasicProperty]`属性も認識する。`[Required]`属性はフィールドの必須性を決定し、そのフィールドをコンパクトフォームに含まない。

この例では、移動平均の期間はほとんどのユーザーが変更する設定です。精度を調整する必要がある場合、ユーザーは高度なモードに切り替えることができます。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.SettingsView">
    <pg:BasicAdvPropertiesPanel x:Name="Settings" ShowSearchBox="True" />
</UserControl>
```

```cs
using System.ComponentModel.DataAnnotations;
using Avalonia.Controls;
using Ecng.ComponentModel;

namespace Guide;

public sealed class AverageSettings
{
    [BasicSetting]
    [Display(Name = "期間")]
    public int Period { get; set; } = 20;

    [Display(Name = "小数点以下の桁数")]
    public int Decimals { get; set; } = 2;
}

public partial class SettingsView : UserControl
{
    public SettingsView()
    {
        InitializeComponent();
        Settings.SelectedObject = new AverageSettings();
    }
}
```

## モードの切り替え

- `SelectedObject` を設定した後、`IsBasicModeAvailable` を確認してください。オブジェクトが表示可能な基本プロパティを持たない場合、パネルは拡張形式を開きます。
- `IsAdvancedMode = true` に設定するとすべてのプロパティが表示され、`IsBasicMode = true` に設定するとコンパクトな形式に戻ります（利用可能であれば）。
- `PlainMaxDepth` はネストされたベースプロパティの展開深度を設定します。値が `0` の場合、パネルはそれらを別々の行に展開しません。
- `PostImmediately` は、入力された値がオブジェクトに送信されるかどうかを制御します。イベント `PropertyValueChanged` および `CellValueChanged` は、同じプロパティの変更について通知します。そのいずれかにサブスクライブして設定を変更済みとしてマークします。ファイルに保存するには、別途アプリケーションコマンドを使用します。

カスタムエディタ、銘柄ソース、またはポートフォリオが必要な場合、または値の検証が必要な場合、[プロパティテーブル](../object_properties_editing_table.md) および [値エディタ](../editors.md) を参照してください。
