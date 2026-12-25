# 基本属性与高级属性

在 Avalonia 中，`BasicAdvPropertiesPanel` 允许您以紧凑的形式开始，并在需要时展开该对象的所有属性。切换视图会保留对该对象的编辑内容。

截图显示了AAPL在基本模式下的情况。表单包含符号、交易所、最小变动价位和成交量步长等字段，部分字段为空。您可以独立选择在基本模式下显示哪些字段，而不受这些字段是否为必填项的限制。

![AAPL 基础模式，价格步长为 0.01，数量步长为 1](../../../../images/gui-basic-advanced-properties-basic.png)

启用 **高级设置**。现在您可以找到公司名称和货币，以及扩展 **外部标识符** 组。要返回紧凑视图，请禁用该开关。

![高级模式中的搜索框以及 Bloomberg、ISIN 等系统的标识符](../../../../images/gui-basic-advanced-properties-advanced.png)

## 选择基本模式下显示的字段

频繁使用的属性请使用 `Ecng.ComponentModel` 中的 `[BasicSetting]` 属性标记。面板也识别 `StockSharp.Xaml.PropertyGrid` 中的 `[BasicProperty]`。`[Required]` 属性负责字段的必填状态，并且不会将该字段包含在紧凑形式中。

在此示例中，移动平均线的周期是大多数用户会更改的设置。当他们需要调整精度时，可以切换到高级模式。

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
    [Display(Name = "期间")]
    public int Period { get; set; } = 20;

    [Display(Name = "小数位数")]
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

## 切换模式

- 设置 `SelectedObject` 后，检查 `IsBasicModeAvailable`。如果对象没有可见的基本属性，面板将打开一个扩展形式。
- 设置 `IsAdvancedMode = true` 可显示所有属性，或设置 `IsBasicMode = true` 在可用时返回紧凑形式。
- `PlainMaxDepth` 设置嵌套基属性的展开深度。当值为 `0` 时，面板不会将其展开为单独的行。
- `PostImmediately` 控制将输入值传输到对象。事件 `PropertyValueChanged` 和 `CellValueChanged` 会通知关于同一属性的变更。订阅其中一个事件以标记设置为已修改。使用单独的应用程序命令保存到文件。

如果需要自定义编辑器、交易品种源或投资组合，或者需要值校验，请参见[属性表](../object_properties_editing_table.md)和[值编辑器](../editors.md)。
