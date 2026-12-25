# Instrument table

The `SecurityGrid` component in Avalonia displays instruments and the latest market data at Level 1. In one row, you can see the code, trading venue, price of the last trade, and best bid and ask prices.

![Instrument table in the picker with prices and sizes at the best bid and ask](../../../../images/gui-security-picker.png)

In the screenshot, the table is part of the [SecurityPicker](picker.md). The search and list of types above the table belong to the selection panel. If the application has already selected the required instruments, include only `SecurityGrid`.

## Populate the table

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Quotes" />
</UserControl>
```

First, fill in `Securities`, then open the required columns by their constant keys. They remain the same regardless of the interface language. One list of instruments is sufficient for reference fields. Prices and volumes are received separately.

```cs
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public partial class QuotesView : UserControl
{
    public QuotesView()
    {
        InitializeComponent();
        foreach (var key in new[] { "LastTradePrice", "BestBidPrice",
            "BestBidVolume", "BestAskPrice", "BestAskVolume", "Volume" })
            Quotes.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Quotes.Securities.Clear();
        Quotes.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Quotes.ProcessLevel1(changes);
}
```

Call `LoadInstruments` in the UI thread. In `UpdateQuotes`, pass quote changes grouped by instrument from the table. For example, `Level1Fields.LastTradePrice` will update the last trade price, and `Level1Fields.BestBidVolume` will update the volume at the best bid.

## Data from a connector

If the application receives quotes through [Connector](xref:StockSharp.Algo.Connector), it can assign them to the property `Quotes.MarketDataProvider` instead of manually calling `ProcessLevel1`. The table reads available values and tracks their changes. The application subscribes to market data.

If the code and trading venue are filled but prices are missing, verify the subscription specifically for this trading venue, ensuring receipt of the relevant Level 1 fields and visibility of the corresponding columns. For example, `Quotes.HideColumn("Volume")` hides the total volume while preserving the volumes of the best quotes. The current row is accessible via `SelectedSecurity`, and all selected rows via `SelectedSecurities`.
