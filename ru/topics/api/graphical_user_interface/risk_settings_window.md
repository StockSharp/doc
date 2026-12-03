# Окно настройки рисков

[RiskWindow](xref:StockSharp.Xaml.RiskWindow) \- Специальное окно для настройки контроля рисков.

![Снимок экрана: Окно настройки рисков](../../../images/api-gui-risk-window.png)

Ниже приведен пример кода вызова окна настройки контроля рисков для стратегии. 

```cs
		private void RiskButton_OnClick(object sender, RoutedEventArgs e)
		{
			var wnd = new RiskWindow();
			wnd.Rules.AddRange(Strategy.RiskManager.Rules.Select(r => r.Clone()));
			if (!wnd.ShowModal(this))
				return;
			Strategy.RiskManager.Rules.Clear();
			Strategy.RiskManager.Rules.AddRange(wnd.Rules);
		}
	  				
```
