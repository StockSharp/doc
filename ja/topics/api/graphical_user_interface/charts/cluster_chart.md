# クラスターチャート

`ClusterProfile` モードでは、各ローソク足内のボリュームプロファイルが表示されます。帯の幅が広いほど、その価格レベルでの取引量が高くなります。隣接するローソク足における最も幅の広い帯の位置を確認することで、最大ボリューム価格がどのように変化したかを追跡できます。

![出来高が最大の価格帯を青い枠で囲んだ五分足のプロファイル](../../../../images/gui-cluster-chart.png)

画像では各ローソク足で出来高が最大の価格帯を青い枠で囲んでいます。たとえば 14:15 の列では、値が 628 のセルが該当します。[ボックスチャート](box_chart.md)では同じ価格帯が塗りつぶされます。同じデータで両方の表示を切り替えられます。

## Avalonia でクラスター表示に切り替える

左のツールバーの上部でクラスタービューを選択します。コードでは、ローソク足シリーズを追加した後で `SelectedCandleStyle` を設定します。スクリーンショットでは12本のローソク足を表示しており、数字が読みやすくなるようにしています。

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class ClusterChartExample
{
    public static void Configure(ChartPanel panel)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.ClusterProfile;
        panel.Chart.VisibleCandleCount = 12;
    }
}
```

パネル内の複数のシリーズのうち1つだけを変更する場合、その `DrawStyle = ChartCandleDrawStyles.ClusterProfile` を設定します。[IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement) を使って表示のカスタマイズを行います。

| プロパティ | 何が変化するか |
|---|---|
| `ClusterLineColor` | クラスタ境界の線色 |
| `ClusterTextColor` | ボリュームラベルの色 |
| `ClusterColor` | プロファイルの中性部分の色 |
| `ClusterMaxColor` | 最大出来高を持つレベルを強調する |

## 入力データの確認

各ローソク足には[価格レベル](xref:StockSharp.Messages.CandleMessage.PriceLevels)が必要です。レベルを含んだローソク足メッセージをチャートに送信してください。期間内の価格と総取引量だけでは、バンドを描画するための十分な情報は提供できません。

方向別の分布を確認するには、各レベルの `BuyVolume` と `SellVolume` を確認してください。ソースが総取引量のみを提供している場合、購入および売却量を分割することはできません。

[レベルごとの出来高を要求する方法](box_chart.md) · [ローソク足シリーズを追加する方法](candle_chart.md)
