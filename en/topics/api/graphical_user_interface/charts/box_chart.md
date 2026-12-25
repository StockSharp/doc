# Box chart

In `BoxVolume` mode each candle appears as a column of cells. Each cell shows the volume traded at a specific price during the interval. This lets you see which prices contributed to the total volume shown in the histogram below a standard chart.

![Volume by price in five-minute candles with the highest volumes shown in blue](../../../../images/gui-box-chart.png)

In the 14:15 candle, the blue cell marks the highest volume at a single price level, 628. The profile to the left of the columns shows how volume is distributed by price across several candles.

## Enable Box mode in Avalonia

Open the price display menu at the top of the left toolbar and select the Box chart. In code, add a candle series before setting `ChartPanel.SelectedCandleStyle`. The setting affects all candle series in the panel. To change just one series, use `IChartCandleElement.DrawStyle`.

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

The settings `FontColor` and `MaxVolumeColor` define the color of labels and the highlighting of the maximum volume. `Timeframe2Multiplier` and `Timeframe3Multiplier` specify the size of groups relative to the original timeframe. For example, a multiplier of `3` for five-minute candles corresponds to a 15-minute group. Group colors are defined via `Timeframe2Color`, `Timeframe2FrameColor`, and `Timeframe3Color`.

With `ShowHorizontalVolumes` enabled, turn on `LocalHorizontalVolumes` to calculate the side profile from visible candles only. Turn the latter setting off to include all loaded candles.

## Required data

The chart reads [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels). Each level has a price `Price`, total volume `TotalVolume`, and buy and sell volumes `BuyVolume` and `SellVolume`. For example, if orders initiated by buyers resulted in 400 units and orders initiated by sellers resulted in 228 units, the total volume of the level equals 628.

When building candles from trades, set `subscription.MarketData.IsCalcVolumeProfile = true` **before** calling `Subscribe`. If the source supplies ready-made candles, check that it populates `PriceLevels`. OHLC prices and total volume alone cannot reconstruct a candle’s volume profile.

If the label "no data" is visible, first check the input candle levels. If cells are present but numbers do not fit, increase the scale or decrease `VisibleCandleCount`.

See also [candle transmission to chart](candle_chart.md) and [clustered representation](cluster_chart.md).
