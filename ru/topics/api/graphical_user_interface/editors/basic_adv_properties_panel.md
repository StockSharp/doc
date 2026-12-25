# Основные и дополнительные свойства

Панель `BasicAdvPropertiesPanel` в Avalonia позволяет начать с короткой формы и при необходимости открыть все доступные свойства того же объекта. Изменения сохраняются в объекте при переключении режима.

На снимке редактируется акция AAPL. В основном режиме видны код, площадка, шаг цены и шаг объёма. Некоторые поля пусты. Состав базовых полей и правила обязательного заполнения задаются независимо.

![Основной режим для AAPL с шагом цены 0,01 и шагом объёма 1](../../../../images/gui-basic-advanced-properties-basic.png)

Включите **Продвинутые настройки**. Теперь можно найти название компании и валюту, а также раскрыть группу **Внешний идентификатор**. Чтобы вернуться к короткой форме, выключите переключатель.

![Расширенный режим с поиском и идентификаторами Bloomberg, ISIN и других систем](../../../../images/gui-basic-advanced-properties-advanced.png)

## Как задать состав короткой формы

Пометьте часто используемые свойства атрибутом `[BasicSetting]` из `Ecng.ComponentModel`. Панель также распознаёт `[BasicProperty]` из `StockSharp.Xaml.PropertyGrid`. Атрибут `[Required]` отвечает за обязательность поля и сам по себе не включает его в короткую форму.

В примере пользователь обычно меняет период средней. Для редких изменений точности он открывает расширенный режим.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.SettingsView">
    <pg:BasicAdvPropertiesPanel x:Name="Settings" ShowSearchBox="True" />
</UserControl>
```

```cs
using System.ComponentModel.DataAnnotations;
using Avalonia.Controls;
using Ecng.ComponentModel;

namespace Guide;

public sealed class AverageSettings
{
    [BasicSetting]
    [Display(Name = "Период")]
    public int Period { get; set; } = 20;

    [Display(Name = "Знаков после запятой")]
    public int Decimals { get; set; } = 2;
}

public partial class SettingsView : UserControl
{
    public SettingsView()
    {
        InitializeComponent();
        Settings.SelectedObject = new AverageSettings();
    }
}
```

## Управление режимом

- После назначения `SelectedObject` проверьте `IsBasicModeAvailable`. Если у объекта нет видимых базовых свойств, панель открывает расширенную форму.
- Установите `IsAdvancedMode = true`, чтобы показать все свойства, или `IsBasicMode = true`, чтобы вернуться к короткой форме, когда она доступна.
- `PlainMaxDepth` задаёт глубину раскрытия вложенных базовых свойств. При значении `0` панель не разворачивает их в отдельные строки.
- `PostImmediately` управляет передачей введённого значения в объект. События `PropertyValueChanged` и `CellValueChanged` сообщают об одной и той же правке. Подпишитесь на одно из них, чтобы отметить настройки как изменённые. Для сохранения в файл используйте отдельную команду приложения.

Если нужны собственные редакторы, источники инструментов и портфелей или проверка значений, см. [таблицу свойств](../object_properties_editing_table.md) и [редакторы значений](../editors.md).
