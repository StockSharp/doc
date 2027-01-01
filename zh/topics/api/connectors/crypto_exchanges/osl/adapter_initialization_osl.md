# OSL 适配器初始化

下面的代码演示如何初始化 [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter)，并将其传递给 [Connector](xref:StockSharp.Algo.Connector)。

此示例使用 OSL Hong Kong 公开行情。若要访问账户，请在连接前将 `Key` 和 `Secret` 属性设置为 `SecureString` 类型的值。

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## 推荐内容

[连接设置窗口](../../../graphical_user_interface/connection_settings_window.md)
