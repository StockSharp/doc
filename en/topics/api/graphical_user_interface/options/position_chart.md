# Options position chart

The `OptionPositionChart` in Avalonia shows how a selected position metric changes at different prices of the underlying asset. The horizontal axis represents the price of the underlying asset, and the vertical axis represents the calculated value. Two lines allow comparing the current valuation with the valuation on the expiration date.

![Current valuation in blue and valuation at expiry in orange for underlying prices from 150 to 210](../../../../images/option-volatility-smile.png)

The screenshot uses sample data. At `180` the blue curve passes through `−4.5` and the orange curve through `−8`. The legend shows the values at the right edge of the chart, where the underlying price is `210`. This example plots precomputed values. To calculate them for a portfolio, use a position model.

## Reproduce the chart in the screenshot

Add a component from the `StockSharp.Xaml.Charting.Specialized` namespace. The `ShowExpiration` property enables the second line.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

For each price, fill in the `OptionPositionValuePoint`. In the constructor, the price, current value, and value at expiration date are passed. The `SetValues` method replaces previous points and selects a scale for the entire range.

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

## Calculate values with a pricing model

To plot delta, pass a configured [options portfolio model](xref:StockSharp.Algo.Derivatives.BasketBlackScholes), a positive underlying price and two UTC timestamps to `ShowDelta`. The underlying instrument must have a positive tick size. `Refresh` uses that increment to plot points from 80% to 120% of the supplied price. Without a model, the method does not recalculate the values.

- `ChartParam` defines what to show on the vertical axis. Available options are premium, delta, gamma, theta, vega, and rho. Volatility calculation requires premium, so the `IV` value is not available here.
- `ShowSeparated = true` plots a separate series for each model in `Model.InnerModels`. Use `false` to display the combined position.
- After price changes, model parameters, or position composition, call `Refresh` again with up-to-date data. To mark the price on an already constructed chart, use `UpdateAssetPriceAnnotation`.

For WPF in `Samples/06_Strategies/09_LiveOptionsQuoting` the [position chart](xref:StockSharp.Xaml.Charting.OptionPositionChart) and a separate volatility smile chart are shown.

See also [volatility quoting](../../options/volatility_trading.md).
