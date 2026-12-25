# オプションのポジションチャート

Avalonia における `OptionPositionChart` は、選択されたポジションメトリクスが、基礎資産の異なる価格に対してどのように変化するかを示します。水平軸は基礎資産の価格を表し、垂直軸は計算された値を表します。2本の線により、現在の評価額と到期日時の評価額を比較できます。

![原資産価格 150～210 に対する現在の評価額を青、満期時の評価額をオレンジで表示](../../../../images/option-volatility-smile.png)

スクリーンショットはサンプルデータを使用しています。`180` で青い曲線は `−4.5` を通り、オレンジの曲線は `−8` を通ります。凡例はチャートの右端での値を示しており、その時点での基本価格は `210` です。この例では事前に計算された値をプロットしています。ポートフォリオに対してこれらの値を計算するには、ポジションモデルを使用してください。

## 画面例のチャートを再現する

`StockSharp.Xaml.Charting.Specialized` パッケージからコンポーネントを追加します。`ShowExpiration` プロパティにより、2行目が表示されます。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

各価格に対して、`OptionPositionValuePoint` を設定してください。コンストラクタでは価格、現在の価値、および到期日時の価値が渡されます。`SetValues` メソッドは以前のポイントを置き換え、全体の範囲に対してスケールを選択します。

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.Algo.Derivatives;
using StockSharp.Xaml.Charting.Specialized;

namespace Guide;

public partial class OptionView : UserControl
{
    public OptionView()
    {
        InitializeComponent();
        var points = new List<OptionPositionValuePoint>();

        for (decimal price = 150; price <= 210; price += 2)
        {
            var distance = price - 180m;
            var current = distance * distance / 26m - 4.5m;
            var atExpiry = Math.Abs(distance) - 8m;
            points.Add(new OptionPositionValuePoint(price, current, atExpiry));
        }

        PositionChart.SetValues(points);
    }

    public void ShowDelta(BasketBlackScholes model, decimal assetPrice,
        DateTime currentTimeUtc, DateTime expirationUtc)
    {
        PositionChart.Model = model;
        PositionChart.ChartParam = BlackScholesGreeks.Delta;
        PositionChart.Refresh(assetPrice, currentTimeUtc, expirationUtc);
    }
}
```

## 価格モデルによる計算

デルタをプロットするには、[オプションポートフォリオモデル](xref:StockSharp.Algo.Derivatives.BasketBlackScholes) を設定したものを、正の基本価格と2つのUTCタイムスタンプを `ShowDelta` に渡します。基本銘柄には正のティックサイズが必要です。`Refresh` はそのインクリメントを使用して、提供された価格の80%から120%までのポイントをプロットします。モデルが設定されていない場合、このメソッドは値を再計算しません。

- `ChartParam` は縦軸に表示する内容を定義しています。利用可能なオプションは、プレミアム、デルタ、ガンマ、シータ、ベガ、ローカルです。ボラティリティの計算にはプレミアムが必要となるため、ここでは `IV` の値は表示できません。
- `ShowSeparated = true` は、`Model.InnerModels` の各モデルに対して別々のシリーズを表示します。`false` を使用すると、位置を合併して表示します。
- 価格の変更、モデルパラメータ、またはポジション構成の後、最新のデータで`Refresh`を再度呼び出してください。既に構築されたチャートに価格をマークするには`UpdateAssetPriceAnnotation`を使用してください。

WPFにおける`Samples/06_Strategies/09_LiveOptionsQuoting`では、[ポジションチャート](xref:StockSharp.Xaml.Charting.OptionPositionChart)および別途表示されるボラティリティスミルチャートが表示されます。

[ボラティリティに基づく気配値の提示](../../options/volatility_trading.md)も参照してください。
