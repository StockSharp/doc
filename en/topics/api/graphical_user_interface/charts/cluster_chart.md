# Cluster chart

The `ClusterProfile` mode shows the volume profile within each candle. The wider the band, the higher the volume of trades at a given price level. By examining the positions of the widest bands across adjacent candles, one can track how the price of maximum volume has changed.

![Five-minute candle profiles with a blue outline around the highest-volume level](../../../../images/gui-cluster-chart.png)

The blue outline marks the highest-volume price level in each candle. In the 14:15 column it surrounds the value 628. The [Box chart](box_chart.md) highlights the same level with a solid fill. Both views use the same data.

## Switch to clusters in Avalonia

Choose the cluster view at the top of the left toolbar. In code, set `SelectedCandleStyle` after adding the candle series. The screenshot shows 12 candles so that the numbers are easy to read.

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

To change just one of several series in the panel, set its `DrawStyle = ChartCandleDrawStyles.ClusterProfile`. Customize the appearance on the [IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement).

| Property | What changes |
|---|---|
| `ClusterLineColor` | Line color of the cluster boundary |
| `ClusterTextColor` | Volume label color |
| `ClusterColor` | Color of the neutral part of the profile |
| `ClusterMaxColor` | Highlighting the level with maximum volume |

## Check the input data

Each candle needs [price levels](xref:StockSharp.Messages.CandleMessage.PriceLevels). Pass the candle message with its levels to the chart. Prices and total volume for the interval alone do not provide enough information to draw the bands.

To see the distribution by direction, check `BuyVolume` and `SellVolume` at each level. If the source provides only the total volume, it is impossible to split it into buy and sell volumes.

[How to request volume by levels](box_chart.md) · [How to add a candlestick series](candle_chart.md)
