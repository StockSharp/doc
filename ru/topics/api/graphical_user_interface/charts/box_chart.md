# Box-график

В режиме `BoxVolume` вместо тела свечи видна вертикальная колонка ячеек. Каждая ячейка соответствует ценовому уровню внутри интервала. Число показывает объём сделок по этой цене. В отличие от обычной гистограммы объёма под графиком, здесь видно, на каких ценах прошли сделки.

![Объёмы по ценам внутри пятиминутных свечей и выделенные синим максимумы](../../../../images/gui-box-chart.png)

На снимке у свечи на отметке 14:15 синим выделен уровень с объёмом 628. Это максимум внутри этой свечи. Слева от колонок показано распределение объёма по ценам сразу для нескольких свечей.

## Как включить режим в Avalonia

В верхней части левой панели откройте список видов цены и выберите Box-график. В коде сначала добавьте свечную серию, затем установите `ChartPanel.SelectedCandleStyle`. Это свойство меняет вид всех свечных серий панели. Для отдельной серии используйте `IChartCandleElement.DrawStyle`.

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class BoxChartExample
{
    public static void Configure(ChartPanel panel, IChartCandleElement candles)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.BoxVolume;
        panel.Chart.VisibleCandleCount = 12;
        candles.ShowHorizontalVolumes = true;
        candles.LocalHorizontalVolumes = true;
    }
}
```

Настройки `FontColor` и `MaxVolumeColor` задают цвет подписей и выделения максимума. `Timeframe2Multiplier` и `Timeframe3Multiplier` задают размер групп относительно исходного интервала. Например, для пятиминутных свечей множитель `3` соответствует группе в 15 минут. Цвета групп задаются через `Timeframe2Color`, `Timeframe2FrameColor` и `Timeframe3Color`.

При включённом `ShowHorizontalVolumes` свойство `LocalHorizontalVolumes` ограничивает расчёт бокового профиля видимыми свечами. Если его выключить, для профиля используются все загруженные свечи.

## Какие данные нужны

График читает [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels). У каждого уровня есть цена `Price`, общий объём `TotalVolume` и объёмы покупок и продаж `BuyVolume` и `SellVolume`. Например, если на сделки по инициативе покупателей пришлось 400 единиц, а по инициативе продавцов — 228, общий объём уровня равен 628.

При построении свечей из сделок включите `subscription.MarketData.IsCalcVolumeProfile = true` **до** вызова `Subscribe`. Если источник возвращает готовые свечи, проверьте, заполнил ли он `PriceLevels`. По четырём ценам и суммарному объёму свечи восстановить распределение по уровням нельзя.

Если видна надпись об отсутствии данных, сначала проверьте уровни входной свечи. Если ячейки есть, а числа не помещаются, увеличьте масштаб или уменьшите `VisibleCandleCount`.

См. также [передачу свечей на график](candle_chart.md) и [кластерное представление](cluster_chart.md).
