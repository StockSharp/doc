# OSL アダプターの初期化

以下のコードは、[OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) を初期化し、それを [Connector](xref:StockSharp.Algo.Connector) に渡す方法を示しています。

この例では OSL Hong Kong の公開データを使用します。口座にアクセスする場合は、接続前に `Key` と `Secret` に `SecureString` 型の値を設定してください。

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## 推奨コンテンツ

[接続設定ウィンドウ](../../../graphical_user_interface/connection_settings_window.md)
