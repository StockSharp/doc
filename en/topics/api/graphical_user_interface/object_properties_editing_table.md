# Object properties editing table

`PropertyGridEx` in Avalonia builds a table based on the properties of the object passed to `SelectedObject`. On the left are property names, and on the right are value editors. The type of editor depends on the property type. For example, for a trading venue you can select a value from a list, and for price tick you can enter a number.

![Advanced AAPL property grid with search and the General and Derivatives groups](../../../images/gui-property-data-grid.png)

In the screenshot, the extended mode is open. Click **Basic settings** to keep the frequently used fields. The link above the table indicates the mode you can switch to. Expand **External ID** to view instrument codes across different systems.

## Display instrument properties

Add a table to the view's markup. In the example, the search and description of the selected property are explicitly included.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

Pass the instrument from the application's reference list. To view the layout as shown in the screenshot, switch to the advanced mode **after** assigning the object. When switching objects, the table re-evaluates whether the object has basic properties.

```cs
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentProperties : UserControl
{
    public InstrumentProperties()
    {
        InitializeComponent();
        Properties.PropertyValueChanged += (_, _) => IsModified = true;
    }

    public bool IsModified { get; private set; }
    public bool CanSave => IsModified && !Properties.HasValidationErrors;

    public void ShowInstrument(Security instrument)
    {
        Properties.SelectedObject = instrument;
        Properties.IsBasicMode = false;
        IsModified = false;
    }
}
```

`IsModified` in the example tracks modifications. The table directly edits the passed instance. If a dialog requires a **Cancel** button, pass the table a working copy and transfer changes back to the original object only after confirmation.

## Select fields and editors

- `UseBasicSettings` selects the view automatically based on attributes. Set it to `false` to always display all fields. The [example with two modes](editors/basic_adv_properties_panel.md) shows how to mark basic properties.
- `HiddenProperties` excludes specified properties, `IsReadOnly` prevents editing. `SearchText` sets the search string programmatically.
- `SecurityProvider`, `ExchangeInfoProvider` and `PortfolioProvider` define sources of instruments, exchange reference data, and portfolios. For a ready-made set of portfolios, you can use `Portfolios`.
- Built-in editors work with [instruments](xref:StockSharp.BusinessEntities.Security), [portfolios](xref:StockSharp.BusinessEntities.Portfolio), [trading venues](xref:StockSharp.BusinessEntities.ExchangeBoard), [units of measurement](xref:StockSharp.Messages.Unit), enumerations, dates, and time intervals. Custom editors can be connected via `EditorProviders`.
- For additional verification, set a `ValueValidator`. Subscribe to `ValidationChanged` if the command's availability depends on `HasValidationErrors`.

An example of using [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) in a WPF window is located in `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml`.
