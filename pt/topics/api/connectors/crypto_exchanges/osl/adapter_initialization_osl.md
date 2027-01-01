# Inicialização do adaptador OSL

O código abaixo demonstra como inicializar o [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) e passá-lo para o [Connector](xref:StockSharp.Algo.Connector).

O exemplo usa dados públicos da OSL Hong Kong. Para acessar a conta, atribua valores do tipo `SecureString` às propriedades `Key` e `Secret` antes de se conectar.

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## Conteúdo recomendado

[Janela de configurações de conexão](../../../graphical_user_interface/connection_settings_window.md)
