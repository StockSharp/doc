# 期权持仓图

Avalonia 中的 `OptionPositionChart` 展示了所选位置指标在基础资产不同价格下的变化情况。横轴表示基础资产的价格，纵轴表示计算出的数值。两条线可用于比较当前估值与到期日估值。

![标的价格从 150 到 210 时的当前估值蓝线与到期估值橙线](../../../../images/option-volatility-smile.png)

截图使用的是示例数据。在 `180` 处，蓝色曲线经过 `−4.5`，橙色曲线经过 `−8`。图例显示了图表右侧边缘的值，此时基础价格为 `210`。此示例绘制的是预计算的值。要为组合计算这些值，请使用仓位模型。

## 重现截图中的图表

从 `StockSharp.Xaml.Charting.Specialized` 命名空间中添加一个组件。`ShowExpiration` 属性可启用第二行。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

对于每个价格，填写 `OptionPositionValuePoint`。在构造函数中，传递价格、当前价值和到期日的价值。`SetValues` 方法会替换先前的点，并为整个范围选择一个刻度。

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

## 用定价模型计算

要绘制delta，请传递一个配置好的[选项组合模型](xref:StockSharp.Algo.Derivatives.BasketBlackScholes)、一个正的标的物价格以及两个UTC时间戳给`ShowDelta`。标的物交易品种必须具有正的逐笔成交大小。`Refresh`会使用该增量来绘制从所提供价格的80%到120%之间的点。如果没有模型，该方法不会重新计算值。

- `ChartParam` 指定纵轴显示的值。可选择权利金、Delta、Gamma、Theta、Vega 或 Rho。计算隐含波动率需要权利金，因此此处不能选择 `IV`。
- `ShowSeparated = true` 为 `Model.InnerModels` 中的每个模型绘制单独的系列。使用 `false` 来显示合并的位置。
- 价格变动、模型参数或持仓结构发生变化后，请再次调用 `Refresh` 并传入最新数据。要为已构建的图表标注价格，请使用 `UpdateAssetPriceAnnotation`。

在 `Samples/06_Strategies/09_LiveOptionsQuoting` 中的 WPF 示例中，显示了[持仓图表](xref:StockSharp.Xaml.Charting.OptionPositionChart) 和一个独立的波动率微笑图表。

另请参见 [波动率报价](../../options/volatility_trading.md)。
