# Instrument picker

Add `SecurityPicker` if the user needs to find an instrument by code and select one or more rows. In Avalonia, this component combines a search bar, filters, and [the instruments table](table.md).

![Search above a list of stocks with last trade, bid and ask prices](../../../../images/gui-security-picker.png)

The screenshot shows **All** in the type filter. Enter `AAPL` and check the venue in the results. Instruments on different venues can share a symbol. To filter by venue, enable `ShowBoardFilter` and set `BoardFilter`.

## Select a single row

In `None` mode, multi-selection is disabled. The user can still select one instrument. The `ShowCommonStatColumns` parameter also displays the columns for the last trade and best quotes.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.InstrumentPicker">
    <DockPanel>
        <TextBlock x:Name="CurrentCode" DockPanel.Dock="Bottom" />
        <ui:SecurityPicker x:Name="Picker" SelectionMode="None"
                           ShowTypeFilter="True" ShowCommonStatColumns="True" />
    </DockPanel>
</UserControl>
```

Pass the ready list with a single `SetSecurities` call. When the user selects a row, the `SecuritySelected` handler displays the identifier below the table. When the selection is removed, it clears the label.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentPicker : UserControl, IDisposable
{
    public InstrumentPicker()
    {
        InitializeComponent();
        Picker.SecuritySelected += OnSelected;
    }

    public Security Selected => Picker.SelectedSecurity;

    public void LoadInstruments(IEnumerable<Security> instruments)
        => Picker.SetSecurities(instruments);

    private void OnSelected(Security instrument)
        => CurrentCode.Text = instrument?.Id ?? string.Empty;

    public void Dispose()
    {
        Picker.SecuritySelected -= OnSelected;
        Picker.Dispose();
    }
}
```

Call `Dispose` when you close the view permanently. Read `Picker.SelectedSecurity` to get the current selection. Assigning the property in code may bypass the handler for user selections.

## Search and refresh the list

- `SearchText` sets the search query and `SecurityTypeFilter` sets the instrument type. `FilteredSecurities` contains the rows that match both filters.
- To select multiple rows, set `SelectionMode="Row"` and read `SelectedSecurities`. Selection of multiple cells is available in `Cell` mode.
- `AddSecurity` and `RemoveSecurity` modify the local list of instruments one by one. To exclude specific instruments from the results, use `ExcludeSecurities`.
- If the application manages the reference data, you can assign a `SecurityProvider`. Market quotes are handled by a separate `MarketDataProvider`. To display data that the application has already received, use `ProcessLevel1`.
- `ShowCommonOptionColumns` opens option fields, including strike and volatility. To access the nested table, use `UnderlyingGrid`.

For WPF, an example of loading instruments into [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) is located in `Samples/01_Basic/01_ConnectAndDownloadInstruments`.
