# Ввод новой заявки

[OrderWindow](xref:StockSharp.Xaml.OrderWindow) \- окно для создания заявки. 

![Снимок экрана: Ввод новой заявки](../../../../images/gui-order-window.png)

Если подключение поддерживает выставление условной заявки (стоп\-лосс, тейк\-профит), то в этом окне можно выставить условную заявку с расширенными условиями установив флаг **Расширенные условия**.

**Основные свойства**

- [OrderWindow.Portfolios](xref:StockSharp.Xaml.OrderWindow.Portfolios) \- список портфелей.
- [OrderWindow.MarketDataProvider](xref:StockSharp.Xaml.OrderWindow.MarketDataProvider) \- поставщик рыночных данных.
- [OrderWindow.SecurityProvider](xref:StockSharp.Xaml.OrderWindow.SecurityProvider) \- поставщик информации об инструментах.
- [OrderWindow.Order](xref:StockSharp.Xaml.OrderWindow.Order) \- созданная заявка.

Ниже показаны фрагменты кода с его использованием. Пример кода взят из *Samples\/01\_Basic\/03\_Orders*.

```cs
...
private readonly Connector _connector = new Connector();
...
private void NewOrderClick(object sender, RoutedEventArgs e)
{
	var wnd = new OrderWindow
	{
		Order = new Order { Security = SecurityPicker.SelectedSecurity },
		SecurityProvider = _connector,
		MarketDataProvider = _connector,
		Portfolios = new PortfolioDataSource(_connector),
	};
	if (wnd.ShowModal(this))
		_connector.RegisterOrder(wnd.Order);
}
						
	  				
```
