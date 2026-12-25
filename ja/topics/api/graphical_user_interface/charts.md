# チャート

Avaloniaデスクトップアプリでローソク足、インジケーター、描画ツールを表示するには `StockSharp.Xaml.Charting.Controls.ChartPanel` を使用します。このパネルは左側に垂直のツールバーを備えたチャートと組み合わせています。コードでチャート領域やシリーズを操作するには [IChart](xref:StockSharp.Charting.IChart) インターフェースを使用します。

![上段に AAPL の五分足と SMA 20、下段に出来高](../../../images/gui-chart-elements.png)

画像には二つのエリアに三つの系列が表示されています。価格と移動平均は同じ目盛りを使います。出来高は単位が異なるため、専用のエリアと縦軸に表示されます。高さを変えるには区切り線の中央をドラッグします。凡例のチェックボックスで系列ごとの表示を切り替えられます。

## 表示形式の選択

| 作業 | 何を使用するか |
|---|---|
| 区間ごとの始値、高値、安値、終値を表示する | [ローソク足チャート](charts/candle_chart.md) |
| インジケーターを重ねる、エリアを追加する、価格の表示方法を変える | [チャートパネル](charts/candle_chart_panel.md) |
| 範囲を強調する、トレンドラインを引く | [注釈](charts/annotations.md) |
| ローソク足内の各価格レベルにおける売買高を読み取る | [ボックスチャート](charts/box_chart.md) |
| 隣り合うローソク足の価格帯別出来高を比較する | [クラスターチャート](charts/cluster_chart.md) |
| 時間の経過に伴う戦略の損益の変化を追う | [エクイティカーブ](charts/equity_curve_chart.md) |
| オプションポジションの価値を異なる下流価格で比較 | [ポジションチャート](options/position_chart.md) |

## チャートの領域と系列

[IChartArea](xref:StockSharp.Charting.IChartArea) はチャートの領域およびその軸を定義します。[IChartElement](xref:StockSharp.Charting.IChartElement) はシリーズの表示方法を決定します。`CreateArea` を呼び出して領域を作成し、`AddArea` でチャートに追加し、`AddElement` を呼び出して各要素をアタッチします。

既存の価格領域の下にボリュームを表示するには、両方の領域に同じ `GroupId` を設定します。ボリュームは、`Histogram` スタイルの線要素を使用します。

```cs
using Ecng.Drawing;
using StockSharp.Charting;

namespace Guide;

public static class VolumeSeries
{
    public static IChartLineElement Add(IChart chart, IChartArea priceArea)
    {
        priceArea.GroupId = "instrument";
        priceArea.Height = 3;

        var area = chart.CreateArea();
        area.GroupId = priceArea.GroupId;
        area.Height = 1;
        area.Title = "数量";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "数量";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

エリアと要素は一度だけ作成します。ローソク足を受け取ったら `chart.CreateData()` でバッチを作成します。同じグループ `data.Group(candle.OpenTime)` にローソク足と、`volume` 要素の値 `(double)candle.TotalVolume` を追加し、`chart.Draw(data)` に渡します。履歴の表示では一つのバッチに複数のグループをまとめられます。こうすると価格と出来高の棒が同じ時刻にそろいます。

## 表示のカスタマイズ

- `ShowLegend` は凡例を制御します。`CrossHair` はクロスヘアを有効にし、`CrossHairAxisLabels` はその座標を軸上に表示します。
- `IsAutoScroll` は、新しいデータが到達した際にウィンドウをスクロールする機能です。`IsAutoRange` は時間軸上の自動範囲選択を制御します。既にロードされた履歴を表示するには、自動スクロールを無効にできます。
- `ShowOverview` は概要バーを表示します。スクリーンショットではオフになっています。
- `Reset` は、データをクリアする必要がある要素のコレクションを取る。インストルメントを切り替える際は、関連するシリーズをクリアし、計算されたインジケータの状態をリセットする。

`Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs` に、軸、インジケーター、注文、取引の設定例が示されています。WPF では [Chart](xref:StockSharp.Xaml.Charting.Chart) と [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel) が提供されています。ウェブアプリケーションについては、[JavaScript チャート](../javascript_ui/charts.md) を参照してください。
