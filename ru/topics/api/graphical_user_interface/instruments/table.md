# Таблица инструментов

Компонент `SecurityGrid` в Avalonia показывает инструменты и последние значения рыночных данных Level 1. В одной строке видны код, площадка, цена последней сделки и лучшие предложения на покупку и продажу.

![Таблица инструментов внутри панели выбора с ценами и объёмами лучших котировок](../../../../images/gui-security-picker.png)

На снимке таблица входит в состав [SecurityPicker](picker.md). Поиск и список типов над таблицей принадлежат панели выбора. Если приложение уже отобрало нужные инструменты, добавьте только `SecurityGrid`.

## Заполнение таблицы

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Quotes" />
</UserControl>
```

Сначала заполните `Securities`, затем откройте нужные столбцы по их постоянным ключам. Они одинаковы при любом языке интерфейса. Одного списка инструментов достаточно для справочных полей. Цены и объёмы поступают отдельно.

```cs
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public partial class QuotesView : UserControl
{
    public QuotesView()
    {
        InitializeComponent();
        foreach (var key in new[] { "LastTradePrice", "BestBidPrice",
            "BestBidVolume", "BestAskPrice", "BestAskVolume", "Volume" })
            Quotes.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Quotes.Securities.Clear();
        Quotes.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Quotes.ProcessLevel1(changes);
}
```

Вызовите `LoadInstruments` в потоке интерфейса. В `UpdateQuotes` передавайте изменения, сгруппированные по инструментам из таблицы. Например, `Level1Fields.LastTradePrice` обновит цену последней сделки, а `Level1Fields.BestBidVolume` — объём по лучшей цене покупки.

## Данные от коннектора

Если приложение получает котировки через [Connector](xref:StockSharp.Algo.Connector), можно назначить его свойству `Quotes.MarketDataProvider` вместо ручного вызова `ProcessLevel1`. Таблица читает доступные значения и отслеживает их изменения. Подписку на рыночные данные оформляет приложение.

Если код и площадка заполнены, а цены отсутствуют, проверьте подписку именно для этой площадки, поступление соответствующих полей Level 1 и видимость столбцов. Например, `Quotes.HideColumn("Volume")` скрывает суммарный объём, сохраняя объёмы лучших котировок. Текущая строка доступна через `SelectedSecurity`, все выбранные строки — через `SelectedSecurities`.
