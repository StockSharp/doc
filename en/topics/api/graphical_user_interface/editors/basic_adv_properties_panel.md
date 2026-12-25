# Basic and advanced properties

In Avalonia, `BasicAdvPropertiesPanel` lets you start with a compact form and open all the properties of the same object when needed. Switching views preserves edits to that object.

The screenshot shows AAPL in basic mode. The form includes the symbol, venue, tick size and volume step. Some fields are empty. You choose which fields appear in basic mode independently of which ones are required.

![Basic mode for AAPL with a price step of 0.01 and a volume step of 1](../../../../images/gui-basic-advanced-properties-basic.png)

Enable **Advanced settings**. Now you can find the company name and currency, as well as expand the **External ID** group. To return to the compact view, disable the switch.

![Advanced mode with search and identifiers from Bloomberg, ISIN and other systems](../../../../images/gui-basic-advanced-properties-advanced.png)

## Choose which fields appear in basic mode

Mark frequently used properties with the `[BasicSetting]` attribute from `Ecng.ComponentModel`. The panel also recognizes `[BasicProperty]` from `StockSharp.Xaml.PropertyGrid`. The `[Required]` attribute is responsible for field mandatory status and does not include the field in the compact form by itself.

In this example, the period of the moving average is the setting most users change. They can switch to advanced mode when they need to adjust precision.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.SettingsView">
    <pg:BasicAdvPropertiesPanel x:Name="Settings" ShowSearchBox="True" />
</UserControl>
```

```cs
using System.ComponentModel.DataAnnotations;
using Avalonia.Controls;
using Ecng.ComponentModel;

namespace Guide;

public sealed class AverageSettings
{
    [BasicSetting]
    [Display(Name = "Period")]
    public int Period { get; set; } = 20;

    [Display(Name = "Decimal places")]
    public int Decimals { get; set; } = 2;
}

public partial class SettingsView : UserControl
{
    public SettingsView()
    {
        InitializeComponent();
        Settings.SelectedObject = new AverageSettings();
    }
}
```

## Switch between modes

- After setting `SelectedObject`, check `IsBasicModeAvailable`. If the object has no visible basic properties, the panel opens an extended form.
- Set `IsAdvancedMode = true` to display all properties, or `IsBasicMode = true` to return to the compact form when available.
- `PlainMaxDepth` sets the depth of expansion for nested base properties. When the value is `0`, the panel does not expand them into separate rows.
- `PostImmediately` controls the transmission of the entered value to the object. Events `PropertyValueChanged` and `CellValueChanged` notify about the same property change. Subscribe to one of them to mark the settings as modified. Use a separate application command to save to file.

If custom editors, instrument sources, or portfolios are needed, or value validation is required, see [properties table](../object_properties_editing_table.md) and [value editors](../editors.md).
