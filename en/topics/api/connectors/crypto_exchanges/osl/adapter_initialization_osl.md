# Initialization of OSL Adapter

The code below demonstrates how to initialize the [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) and pass it to the [Connector](xref:StockSharp.Algo.Connector).

The example uses public OSL Hong Kong data. For account access, set the `Key` and `Secret` properties to `SecureString` values before connecting.

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## Recommended content

[Connection settings window](../../../graphical_user_interface/connection_settings_window.md)
