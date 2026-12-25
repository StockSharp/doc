# Окно выбора портфеля

В Avalonia `PortfolioPickerWindow` открывается поверх родительского окна и возвращает выбранный [портфель](xref:StockSharp.BusinessEntities.Portfolio). Пользователь может сравнить начальную, текущую и заблокированную суммы до подтверждения выбора.

![Выбор из пяти портфелей по названию и денежным показателям](../../../../images/gui-portfolio-picker-window.png)

Введите часть названия в поле **Поиск**. Например, по запросу `Main` в приведённом списке можно найти `Main Account`. Счётчик над таблицей показывает, сколько строк прошло фильтр. Дважды щёлкните строку или выделите её и нажмите **ОК**.

## Как получить результат в Avalonia

Передайте доступные портфели в `SetPortfolios`. Если портфель уже выбран в приложении, назначьте его в `SelectedPortfolio` после заполнения списка. Окно возвращает результат через `ShowDialog<Portfolio>`. При отмене результат равен `null`, поэтому в примере прежний выбор сохраняется.

```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Xaml;

namespace Guide;

public static class PortfolioSelection
{
    public static async Task<Portfolio> ChooseAsync(
        Window owner, IEnumerable<Portfolio> available, Portfolio current)
    {
        using var dialog = new PortfolioPickerWindow();
        dialog.SetPortfolios(available);
        dialog.SelectedPortfolio = current;

        var selected = await dialog.ShowDialog<Portfolio>(owner);
        return selected ?? current;
    }
}
```

Вызовите `await PortfolioSelection.ChooseAsync(this, portfolios, current)` из обработчика в родительском окне. При первом открытии без выбранного портфеля можно передать `null`. В этом случае после отмены выбор останется пустым.

Если портфели поступают от поставщика, задайте `PortfolioProvider` вместо разовой загрузки списка. Для ручного обновления доступны `AddPortfolio`, `RemovePortfolio` и `ClearPortfolios`. Свойство `PortfolioFilter` позволяет задать начальный текст поиска.

В приложении WPF [окно выбора портфеля](xref:StockSharp.Xaml.PortfolioPickerWindow) сообщает о подтверждении через `DialogResult`. После подтверждения прочитайте `SelectedPortfolio`.
