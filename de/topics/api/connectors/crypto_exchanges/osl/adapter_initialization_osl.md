# Initialisierung des OSL-Adapters

Der folgende Code zeigt, wie man den [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) initialisiert und ihn an den [Connector](xref:StockSharp.Algo.Connector) übergibt.

Das Beispiel nutzt öffentliche Daten von OSL Hong Kong. Für den Kontozugriff weisen Sie den Eigenschaften `Key` und `Secret` vor dem Verbindungsaufbau Werte vom Typ `SecureString` zu.

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## Empfohlener Inhalt

[Fenster für Verbindungseinstellungen](../../../graphical_user_interface/connection_settings_window.md)
