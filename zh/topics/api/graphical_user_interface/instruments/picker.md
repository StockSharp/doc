# 选择交易品种

如果用户需要根据代码查找交易品种并选择一个或多个行，则添加 `SecurityPicker`。在 Avalonia 中，该组件结合了搜索栏、过滤器和[交易品种表格](table.md)。

![股票列表上方的搜索框及列表中的最新成交价、买价和卖价](../../../../images/gui-security-picker.png)

截图显示了**所有**在类型过滤器中。输入 `AAPL` 并检查结果中的交易所。不同交易所上的交易品种可以共享一个符号。要按交易所过滤，启用 `ShowBoardFilter` 并设置 `BoardFilter`。

## 选择单行

在 `None` 模式下，多选功能被禁用。用户仍可选择一个交易品种。`ShowCommonStatColumns` 参数还会显示最近一笔交易和最优报价的列。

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

通过单次 `SetSecurities` 调用传递就绪列表。当用户选择一行时，`SecuritySelected` 事件处理器会在表格下方显示标识符；当选择被移除时，它会清除该标签。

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

在永久关闭视图时，请调用 `Dispose`。通过读取 `Picker.SelectedSecurity` 可获取当前选择。在代码中赋值该属性可能会绕过用户选择的处理程序。

## 搜索和更新列表

- `SearchText` 设置搜索查询，`SecurityTypeFilter` 设置交易品种类型。`FilteredSecurities` 包含匹配两个过滤器的行。
- 要选择多行，请设置 `SelectionMode="Row"` 并读取 `SelectedSecurities`。多单元格选择在 `Cell` 模式下可用。
- `AddSecurity` 和 `RemoveSecurity` 逐个修改本地交易品种列表。要排除特定交易品种以排除结果，使用 `ExcludeSecurities`。
- 如果应用程序管理参考数据，可以分配一个 `SecurityProvider`。市场报价由独立的 `MarketDataProvider` 处理。要显示应用程序已接收的数据，使用 `ProcessLevel1`。
- `ShowCommonOptionColumns` 显示期权字段，包括行权价和波动率。要访问嵌套表格，请使用 `UnderlyingGrid`。

对于 WPF，将交易品种加载到 [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) 的示例位于 `Samples/01_Basic/01_ConnectAndDownloadInstruments`。
