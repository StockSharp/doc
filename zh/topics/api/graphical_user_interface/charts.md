# 图表

使用 `StockSharp.Xaml.Charting.Controls.ChartPanel` 在 Avalonia 桌面应用程序中显示 K线、指标和绘图工具。该面板结合了一个图表和左侧的垂直工具栏。通过 [IChart](xref:StockSharp.Charting.IChart) 接口在代码中操作图表区域和系列。

![上方为 AAPL 五分钟 K 线和 SMA 20，下方为成交量](../../../images/gui-chart-elements.png)

截图显示了两个图表区域中的三个系列。价格和移动平均线共享一个坐标轴，而成交量使用不同的单位，因此拥有独立的区域和垂直坐标轴。拖动区域之间的分隔线以调整它们的大小。使用图例中的复选框来显示或隐藏某个系列。

## 选择显示方式

| 任务 | 使用什么 |
|---|---|
| 显示区间内的开盘价、最高价、最低价和收盘价 | [K线图](charts/candle_chart.md) |
| 在图表上叠加指标、添加区域或更改价格显示方式 | [图表面板](charts/candle_chart_panel.md) |
| 高亮一个范围或绘制趋势线 | [注释](charts/annotations.md) |
| 读取K线每个价格水平的成交量 | [箱线图](charts/box_chart.md) |
| 比较相邻K线中价格水平上的成交量分布情况 | [簇状图](charts/cluster_chart.md) |
| 跟踪策略随时间的表现 | [收益曲线](charts/equity_curve_chart.md) |
| 比较期权头寸在不同标的物价格下的价值 | [头寸图表](options/position_chart.md) |

## 图表区域和数据序列

一个[IChartArea](xref:StockSharp.Charting.IChartArea)定义了图表的区域及其坐标轴。一个[IChartElement](xref:StockSharp.Charting.IChartElement)决定了如何显示一个系列。调用`CreateArea`创建区域，`AddArea`将其添加到图表中，`AddElement`用于附加每个元素。

要显示在现有价格区域下方的成交量，请为这两个区域赋予相同的 `GroupId`。使用带有 `Histogram` 风格的线元素来表示成交量。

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
        area.Title = "量";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "量";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

区域和元素只需创建一次。每收到一根 K线，就通过 `chart.CreateData()` 创建一个批次。在同一组 `data.Group(candle.OpenTime)` 中加入 K线及 `volume` 元素的值 `(double)candle.TotalVolume`。将批次传给 `chart.Draw(data)`。绘制历史数据时可在一个批次中包含多个组，这样价格与成交量柱就会对齐到同一时间点。

## 调整显示设置

- `ShowLegend` 控制图例。`CrossHair` 启用十字线，`CrossHairAxisLabels` 显示其在坐标轴上的坐标。
- `IsAutoScroll` 会随着新数据的到达自动滚动窗口。`IsAutoRange` 控制时间轴上的自动范围选择。若想查看已加载的历史数据，可以禁用自动滚动。
- `ShowOverview` 显示概览条。在截图中它是关闭的。
- `Reset` 接收一个需要清除数据的元素集合。在切换交易品种时，清除相关的系列数据，并重置计算指标的状态。

参见 `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs`，了解如何配置坐标轴、指标、委托和交易。WPF 提供了 [Chart](xref:StockSharp.Xaml.Charting.Chart) 和 [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel)。对于 Web 应用程序，请参见 [JavaScript 图表](../javascript_ui/charts.md)。
