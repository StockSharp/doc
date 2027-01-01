# Инициализация адаптера OSL

Код ниже демонстрирует, как инициализировать [OSLMessageAdapter](xref:StockSharp.OSL.OSLMessageAdapter) и передать его в [Connector](xref:StockSharp.Algo.Connector).

Пример подключает публичные данные OSL Hong Kong. Для работы со счётом задайте свойства `Key` и `Secret` типа `SecureString` перед подключением.

```cs
var connector = new Connector();
var adapter = new OSLMessageAdapter(connector.TransactionIdGenerator)
{
	IsProfessional = false,
};
connector.Adapter.InnerAdapters.Add(adapter);
connector.Connect();
```

## См. также

[Окно настройки подключений](../../../graphical_user_interface/connection_settings_window.md)
