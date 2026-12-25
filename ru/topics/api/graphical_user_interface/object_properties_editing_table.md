# Таблица редактирования свойств объектов

`PropertyGridEx` в Avalonia строит таблицу по свойствам объекта, переданного в `SelectedObject`. Слева находятся названия свойств, справа — редакторы значений. Тип редактора зависит от типа свойства. Например, для площадки можно выбрать значение из списка, а для шага цены — ввести число.

![Расширенная таблица свойств AAPL с поиском, группами «Основные» и «Деривативы»](../../../images/gui-property-data-grid.png)

На снимке открыт расширенный режим. Нажмите **Базовые настройки**, чтобы оставить часто используемые поля. Ссылка над таблицей показывает режим, в который можно перейти. Раскройте **Внешний идентификатор**, чтобы увидеть коды инструмента в разных системах.

## Как показать свойства инструмента

Добавьте таблицу в разметку представления. В примере поиск и описание выбранного свойства включены явно.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

Передайте инструмент из справочника приложения. Для вида, как на снимке, переключитесь в расширенный режим **после** назначения объекта. При смене объекта таблица заново определяет, есть ли у него базовые свойства.

```cs
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentProperties : UserControl
{
    public InstrumentProperties()
    {
        InitializeComponent();
        Properties.PropertyValueChanged += (_, _) => IsModified = true;
    }

    public bool IsModified { get; private set; }
    public bool CanSave => IsModified && !Properties.HasValidationErrors;

    public void ShowInstrument(Security instrument)
    {
        Properties.SelectedObject = instrument;
        Properties.IsBasicMode = false;
        IsModified = false;
    }
}
```

`IsModified` в примере отслеживает правки. Сама таблица редактирует переданный экземпляр. Если в диалоге нужна кнопка **Отмена**, передайте в таблицу рабочую копию и переносите изменения в исходный объект только после подтверждения.

## Выбор полей и редакторов

- `UseBasicSettings` включает автоматический выбор режима по атрибутам. Установите `false`, если таблица всегда должна показывать полный набор полей. Как пометить базовые свойства, показано в [примере с двумя режимами](editors/basic_adv_properties_panel.md).
- `HiddenProperties` исключает указанные свойства, `IsReadOnly` запрещает редактирование. `SearchText` задаёт строку поиска программно.
- `SecurityProvider`, `ExchangeInfoProvider` и `PortfolioProvider` задают источники инструментов, биржевых справочников и портфелей. Для готового набора портфелей можно использовать `Portfolios`.
- Встроенные редакторы работают в том числе с [инструментами](xref:StockSharp.BusinessEntities.Security), [портфелями](xref:StockSharp.BusinessEntities.Portfolio), [площадками](xref:StockSharp.BusinessEntities.ExchangeBoard), [единицами измерения](xref:StockSharp.Messages.Unit), перечислениями, датами и интервалами времени. Свои редакторы можно подключить через `EditorProviders`.
- Для дополнительной проверки задайте `ValueValidator`. Подпишитесь на `ValidationChanged`, если доступность команды сохранения зависит от `HasValidationErrors`.

Пример использования [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) в окне WPF находится в `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml`.
