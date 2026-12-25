# 用于编辑对象属性的表格

`PropertyGridEx` 在 Avalonia 中基于传递给 `SelectedObject` 的对象的属性构建一个表格。左侧是属性名称，右侧是值编辑器。编辑器的类型取决于属性的类型。例如，对于交易品种，可以从列表中选择一个值；对于价格步长，则可以输入一个数字。

![AAPL 高级属性表中的搜索框、基本属性组和衍生品组](../../../images/gui-property-data-grid.png)

在截图中，扩展模式已打开。点击 **基本设置** 以保留常用字段。表格上方的链接指示了您可以切换的模式。展开 **外部标识符** 以查看不同系统中的交易品种代码。

## 显示交易品种的属性

在视图的标记中添加一个表格。在示例中，明确包含了所选属性的搜索和描述。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

从应用程序的品种列表中传入交易品种。要得到截图中的布局，请在指定对象**之后**切换到高级模式。每次更换对象时，表格都会重新判断该对象是否有基础属性。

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

示例中的 `IsModified` 跟踪修改情况。表格会直接编辑传入的实例。如果对话框需要一个 **取消** 按钮，应向表格传递一个工作副本，并且只有在确认后才将更改回传到原始对象。

## 选择字段和编辑器

- `UseBasicSettings` 根据特性自动选择模式。若要始终显示全部字段，请设为 `false`。如何标记基本属性，请参阅[两种模式的示例](editors/basic_adv_properties_panel.md)。
- `HiddenProperties` 排除指定的属性，`IsReadOnly` 阻止编辑。`SearchText` 通过程序设置搜索字符串。
- `SecurityProvider`、`ExchangeInfoProvider` 和 `PortfolioProvider` 定义了交易品种、交易所参考数据和组合的来源。对于现成的组合集合，可以使用 `Portfolios`。
- 内置编辑器支持 [交易品种](xref:StockSharp.BusinessEntities.Security)、[组合](xref:StockSharp.BusinessEntities.Portfolio)、[交易所](xref:StockSharp.BusinessEntities.ExchangeBoard)、[计量单位](xref:StockSharp.Messages.Unit)、枚举、日期和时间间隔。自定义编辑器可通过 `EditorProviders` 连接。
- 为了进行额外验证，设置一个 `ValueValidator`。如果命令的可用性取决于 `HasValidationErrors`，则订阅 `ValidationChanged`。

在 `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml` 中，展示了如何在 WPF 窗口中使用 [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx)。
