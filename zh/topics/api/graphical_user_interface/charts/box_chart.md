# 箱形图

在 `BoxVolume` 模式下，每根K线显示为一列单元格。每个单元格表示在特定价格区间内交易的成交量。这使得您能够看到哪些价格对图表下方柱状图中显示的总成交量做出了贡献。

![五分钟 K 线的分价成交量，蓝色标出成交量最大的价位](../../../../images/gui-box-chart.png)

在14:15的K线中，蓝色单元格标示了单个价格水平上的最高成交量，为628。柱状图左侧的曲线显示了多根K线中按价格分布的成交量情况。

## 在 Avalonia 中启用 Box 模式

在左侧工具栏顶部的价格显示菜单中选择“模块”图表。在设置 `ChartPanel.SelectedCandleStyle` 之前，代码中需先添加一个K线系列。该设置会影响面板中的所有K线系列。若只想更改其中一个系列，应使用 `IChartCandleElement.DrawStyle`。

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

设置 `FontColor` 和 `MaxVolumeColor` 定义标签的颜色以及最大成交量的高亮颜色。`Timeframe2Multiplier` 和 `Timeframe3Multiplier` 指定了组相对于原始时间框架的大小。例如，五分钟K线的乘数为 `3` 对应于15分钟的组。组颜色通过 `Timeframe2Color`、`Timeframe2FrameColor` 和 `Timeframe3Color` 定义。

启用 `ShowHorizontalVolumes` 时，开启 `LocalHorizontalVolumes` 以仅从可见K线计算侧边轮廓。关闭后者设置以包含所有加载的K线。

## 所需数据

图表读取 [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels)。每个层级包含一个价格 `Price`、总成交量 `TotalVolume`，以及买入和卖出成交量 `BuyVolume` 和 `SellVolume`。例如，如果由买方发起的订单导致了400单位的成交，而由卖方发起的订单导致了228单位的成交，则该层级的总成交量等于628。

使用逐笔成交构建 K线时，请在调用 `Subscribe` **之前** 设置 `subscription.MarketData.IsCalcVolumeProfile = true`。若数据源直接返回 K线，请检查它是否填充了 `PriceLevels`。仅凭开盘价、最高价、最低价、收盘价和总成交量无法还原各价位的成交量分布。

如果出现“无数据”标签，首先检查输入的K线级别。如果单元格存在但数值不匹配，则增大比例或减小 `VisibleCandleCount`。

另请参见 [K线传输到图表](candle_chart.md) 和 [聚类表示](cluster_chart.md)。
