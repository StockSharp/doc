# 簇状图

`ClusterProfile` 模式显示每个K线内的成交量分布。带宽越宽，表示在某一价格水平上的交易量越大。通过观察相邻K线中 widest bands 的位置，可以追踪最大成交量价格的变化。

![五分钟 K 线的成交量分布，蓝框标出成交量最大的价位](../../../../images/gui-cluster-chart.png)

蓝色轮廓线标记了每根K线中成交量最大的价格水平。在14:15列中，它包围了628这个数值。[盒状图](box_chart.md) 用实心填充突出显示了同一水平。两种视图使用相同的数据。

## 在 Avalonia 中切换到簇状图

在左侧工具栏顶部选择集群视图。在添加K线系列后，通过代码设置 `SelectedCandleStyle`。截图显示了12根K线，以便数字更易阅读。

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

要仅更改面板中多个系列中的一个，将其 `DrawStyle = ChartCandleDrawStyles.ClusterProfile`。在 [IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement) 上自定义外观。

| 属性 | 什么发生变化 |
|---|---|
| `ClusterLineColor` | 集群边界线的颜色 |
| `ClusterTextColor` | 成交量标签颜色 |
| `ClusterColor` | 中性部分的轮廓颜色 |
| `ClusterMaxColor` | 高亮最大成交量的级别 |

## 检查输入数据

每根K线都需要[价格水平](xref:StockSharp.Messages.CandleMessage.PriceLevels)。将包含其水平信息的K线消息传递给图表。仅价格和区间内的总成交量无法提供足够的信息来绘制通道。

要查看按方向的分布情况，请检查每个层级的 `BuyVolume` 和 `SellVolume`。如果源数据仅提供总成交量，则无法将其拆分为买入和卖出成交量。

[如何按层级请求成交量](box_chart.md) · [如何添加K线系列](candle_chart.md)
