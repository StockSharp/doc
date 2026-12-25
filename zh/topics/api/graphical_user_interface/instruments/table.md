# 交易品种列表

Avalonia 中的 `SecurityGrid` 组件显示交易品种及最新的 Level 1 行情。同一行中可以看到代码、交易所、最新成交价和最优买卖价。

![品种选择器中的列表，显示最优买卖价及对应数量](../../../../images/gui-security-picker.png)

在截图中，表格是[SecurityPicker](picker.md)的一部分。表格上方的搜索和类型列表属于选择面板。如果应用程序已经选择了所需的交易品种，则仅包含 `SecurityGrid`。

## 填充列表

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Quotes" />
</UserControl>
```

首先，填写 `Securities`，然后通过其常量键打开所需的列。这些列的键值与界面语言无关。一个交易品种列表足以用于参考字段。价格和成交量是分开接收的。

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

在UI线程中调用 `LoadInstruments`。在 `UpdateQuotes` 中，将来自表格的按交易品种分组的报价变化传递过去。例如，`Level1Fields.LastTradePrice` 会更新最新成交价，而 `Level1Fields.BestBidVolume` 会更新最佳买入价的成交量。

## 来自连接器的数据

如果应用程序通过[Connector](xref:StockSharp.Algo.Connector)接收报价，可以将其分配给属性 `Quotes.MarketDataProvider`，而无需手动调用 `ProcessLevel1`。表格读取可用值并跟踪其变化。应用程序订阅市场数据。

如果代码和交易所已填写但价格缺失，请检查针对该交易所的具体订阅设置，确保接收到相关的Level 1字段，并确认相应的列可见。例如，`Quotes.HideColumn("Volume")` 会隐藏总成交量，同时保留最优报价的成交量。当前行可通过 `SelectedSecurity` 访问，所有选中行可通过 `SelectedSecurities` 访问。
