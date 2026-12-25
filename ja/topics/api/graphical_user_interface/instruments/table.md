# 銘柄一覧

Avalonia における `SecurityGrid` コンポーネントは、銘柄およびレベル1の最新市場データを表示します。1行に、コード、取引所、最新取引価格、および最良の買い注文と売り注文価格が表示されます。

![銘柄選択パネルに表示された最良売買気配の価格と数量](../../../../images/gui-security-picker.png)

スクリーンショットでは、テーブルは[SecurityPicker](picker.md)の一部です。テーブルの上にある検索およびタイプのリストは選択パネルに属します。アプリケーションがすでに必要な銘柄を選択している場合は、`SecurityGrid`のみを含めます。

## 一覧への銘柄の追加

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Quotes" />
</UserControl>
```

まず、`Securities` を入力し、定数キーで必要な列を表示してください。インターフェース言語に関わらず、これらは常に同じになります。参照フィールドには1つの銘柄リストが十分です。価格と数量は別々に受信されます。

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
            Quotes.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Quotes.Securities.Clear();
        Quotes.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Quotes.ProcessLevel1(changes);
}
```

UIスレッドで `LoadInstruments` を呼び出してください。`UpdateQuotes` では、テーブルからインストルメンツごとにグループ化されたクオートの変更を渡してください。たとえば、`Level1Fields.LastTradePrice` は最終取引価格を更新し、`Level1Fields.BestBidVolume` は最善買いのボリュームを更新します。

## コネクタからのデータ

アプリケーションが[Connector](xref:StockSharp.Algo.Connector)を通じてクオートを受け取った場合、`Quotes.MarketDataProvider` プロパティに割り当てることができ、`ProcessLevel1` を手動で呼び出す必要はありません。テーブルは利用可能な値を読み取り、その変更を追跡します。アプリケーションは市場データにサブスクライブします。

コードと取引所が入力されている場合に価格情報が欠如している場合は、この取引所に特化したサブスクリプションを確認し、関連するレベル1フィールドの受信および対応する列の表示があることを確認してください。たとえば、`Quotes.HideColumn("Volume")` により総取引量が隠されますが、最善取引の取引量は保持されます。現在の行は `SelectedSecurity` でアクセス可能であり、すべての選択された行は `SelectedSecurities` で取得できます。
