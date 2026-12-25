# Выбор инструмента

Добавьте `SecurityPicker`, если пользователю нужно найти инструмент по коду и выбрать одну или несколько строк. В Avalonia этот компонент объединяет строку поиска, фильтры и [таблицу инструментов](table.md).

![Поиск над списком акций с ценами последней сделки, покупки и продажи](../../../../images/gui-security-picker.png)

На снимке в фильтре типа выбрано **Все**. Введите `AAPL` и проверьте площадку в найденной строке. Один и тот же код может встречаться на нескольких площадках. Для дополнительного отбора включите `ShowBoardFilter` и задайте `BoardFilter`.

## Выбор одной строки

В режиме `None` отключено множественное выделение. Пользователь по-прежнему может выбрать один инструмент. Параметр `ShowCommonStatColumns` открывает в том числе столбцы последней сделки и лучших котировок.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.InstrumentPicker">
    <DockPanel>
        <TextBlock x:Name="CurrentCode" DockPanel.Dock="Bottom" />
        <ui:SecurityPicker x:Name="Picker" SelectionMode="None"
                           ShowTypeFilter="True" ShowCommonStatColumns="True" />
    </DockPanel>
</UserControl>
```

Передайте готовый список одним вызовом `SetSecurities`. Когда пользователь выбирает строку, обработчик `SecuritySelected` выводит идентификатор под таблицей. При снятии выделения он очищает подпись.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentPicker : UserControl, IDisposable
{
    public InstrumentPicker()
    {
        InitializeComponent();
        Picker.SecuritySelected += OnSelected;
    }

    public Security Selected => Picker.SelectedSecurity;

    public void LoadInstruments(IEnumerable<Security> instruments)
        => Picker.SetSecurities(instruments);

    private void OnSelected(Security instrument)
        => CurrentCode.Text = instrument?.Id ?? string.Empty;

    public void Dispose()
    {
        Picker.SecuritySelected -= OnSelected;
        Picker.Dispose();
    }
}
```

При окончательном закрытии представления вызовите `Dispose`. Для чтения текущего выбора используйте `Picker.SelectedSecurity`. Если присвоить значение этому свойству из кода, обработчик пользовательского выбора может не вызваться.

## Поиск и обновление списка

- `SearchText` задаёт текст поиска, `SecurityTypeFilter` — тип инструмента. `FilteredSecurities` содержит строки, оставшиеся после фильтрации.
- Для выбора нескольких строк установите `SelectionMode="Row"` и читайте `SelectedSecurities`. Выбор нескольких ячеек доступен в режиме `Cell`.
- `AddSecurity` и `RemoveSecurity` меняют локальный список по одному инструменту. Чтобы исключить определённые инструменты из результатов, используйте `ExcludeSecurities`.
- Если справочником управляет приложение, можно назначить `SecurityProvider`. За котировки отвечает отдельный `MarketDataProvider`. Чтобы отобразить данные, которые приложение уже получило, используйте `ProcessLevel1`.
- `ShowCommonOptionColumns` открывает поля опционов, включая страйк и волатильность. Для доступа к вложенной таблице используйте `UnderlyingGrid`.

Для WPF пример загрузки инструментов в [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) находится в `Samples/01_Basic/01_ConnectAndDownloadInstruments`.
