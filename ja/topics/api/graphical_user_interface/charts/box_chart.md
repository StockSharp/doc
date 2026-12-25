# ボックスチャート

`BoxVolume` モードでは、ローソク足がセルの列として表示されます。各セルは、特定の価格での取引量を区間ごとに示します。これにより、標準チャートの下にあるヒストグラムに表示される総取引量がどの価格で生じたかを確認できます。

![五分足の価格帯別出来高と青で強調された最大出来高](../../../../images/gui-box-chart.png)

14:15のローソク足において、青いセルは単一の価格レベル628での最高取引量を示しています。列の左側のプロファイルは、複数のローソク足において価格ごとの取引量の分布を示しています。

## Avalonia でボックス表示に切り替える

左のツールバーの上部にある価格表示メニューを開き、ボックスチャートを選択します。コード上で `ChartPanel.SelectedCandleStyle` を設定する前に、ローソク足シリーズを追加します。この設定はパネル内のすべてのローソク足シリーズに影響を与えます。1つのシリーズだけを変更する場合は、`IChartCandleElement.DrawStyle` を使用します。

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class BoxChartExample
{
    public static void Configure(ChartPanel panel, IChartCandleElement candles)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.BoxVolume;
        panel.Chart.VisibleCandleCount = 12;
        candles.ShowHorizontalVolumes = true;
        candles.LocalHorizontalVolumes = true;
    }
}
```

`FontColor` はラベルの色、`MaxVolumeColor` は出来高が最大の価格帯の強調色です。`Timeframe2Multiplier` と `Timeframe3Multiplier` は元の時間足に対するグループの倍率です。たとえば五分足で倍率を `3` にすると 15 分単位になります。グループの色は `Timeframe2Color`、`Timeframe2FrameColor`、`Timeframe3Color` で指定します。

`ShowHorizontalVolumes` が有効である場合、`LocalHorizontalVolumes` をオンにし、可視ローソク足のみからサイドプロファイルを計算します。後者の設定をオフにすると、すべてのロードされたローソク足を含みます。

## 必要なデータ

チャートは [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels) を読み取ります。各レベルには価格 `Price`、総取引量 `TotalVolume`、買い注文量 `BuyVolume` および売り注文量 `SellVolume` が含まれます。たとえば、買い側が発行した注文により400単位、売り側が発行した注文により228単位の約定が生じた場合、そのレベルの総取引量は628になります。

約定データからローソク足を作成する場合は、`subscription.MarketData.IsCalcVolumeProfile = true` を設定してから `Subscribe` を呼び出します。設定は必ず呼び出しの**前**に行ってください。作成済みのローソク足を取得する場合は、配信元が `PriceLevels` に値を設定しているか確認してください。四本値と合計出来高だけでは価格帯別の出来高を復元できません。

「データなし」というラベルが表示されている場合、まず入力されたローソク足のレベルを確認してください。セルが存在しているものの数値が収まらない場合は、スケールを増加させたり、`VisibleCandleCount` を減少させたりしてください。

また、[ローソク足のチャートへの送信](candle_chart.md) および [クラスタ表示](cluster_chart.md) をご参照ください。
