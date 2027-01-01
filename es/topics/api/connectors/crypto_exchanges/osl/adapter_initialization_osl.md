# Inicialización del adaptador OSL

El siguiente código muestra cómo inicializar [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) y pasarlo a [Connector](xref:StockSharp.Algo.Connector).

El ejemplo utiliza datos públicos de OSL Hong Kong. Para acceder a la cuenta, asigne valores de tipo `SecureString` a `Key` y `Secret` antes de conectarse.

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## Contenido recomendado

[Ventana de configuración de conexión](../../../graphical_user_interface/connection_settings_window.md)
