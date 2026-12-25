# Графики

В настольном приложении на Avalonia для свечей, индикаторов и графических инструментов используйте `StockSharp.Xaml.Charting.Controls.ChartPanel`. Панель содержит сам график и вертикальную панель инструментов слева. Для программной работы с областями и сериями используйте интерфейс [IChart](xref:StockSharp.Charting.IChart).

![Пятиминутные свечи AAPL и SMA 20 в верхней области, объём в нижней](../../../images/gui-chart-elements.png)

На снимке показаны три серии в двух областях. Цена и скользящая средняя используют одну шкалу. Объём измеряется в других единицах, поэтому у него своя область и своя вертикальная шкала. Чтобы изменить высоту областей, потяните разделитель за середину. Флажок в легенде скрывает или показывает отдельную серию.

## Как выбрать представление

| Задача | Что использовать |
|---|---|
| Показать цену открытия, максимум, минимум и цену закрытия за интервал | [Свечной график](charts/candle_chart.md) |
| Наложить индикатор, добавить область или изменить вид цены | [Панель графика](charts/candle_chart_panel.md) |
| Выделить диапазон или провести линию тренда | [Аннотации](charts/annotations.md) |
| Прочитать объём на каждом ценовом уровне свечи | [Box-график](charts/box_chart.md) |
| Сопоставить распределение объёма по ценам у соседних свечей | [Кластеры](charts/cluster_chart.md) |
| Проследить изменение результата стратегии во времени | [График эквити](charts/equity_curve_chart.md) |
| Сравнить оценку позиции по опционам при разных ценах базового актива | [График позиции](options/position_chart.md) |

## Области и серии

Область [IChartArea](xref:StockSharp.Charting.IChartArea) задаёт место на графике и оси. Элемент [IChartElement](xref:StockSharp.Charting.IChartElement) определяет, как отобразить серию. Создайте область через `CreateArea`, добавьте её вызовом `AddArea`, затем привяжите к ней элементы через `AddElement`.

Например, к существующей области цены можно добавить нижнюю область для объёма. Обеим областям присваивается один `GroupId`. Для гистограммы используется линейный элемент со стилем `Histogram`.

```cs
using Ecng.Drawing;
using StockSharp.Charting;

namespace Guide;

public static class VolumeSeries
{
    public static IChartLineElement Add(IChart chart, IChartArea priceArea)
    {
        priceArea.GroupId = "instrument";
        priceArea.Height = 3;

        var area = chart.CreateArea();
        area.GroupId = priceArea.GroupId;
        area.Height = 1;
        area.Title = "Объём";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "Объём";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

Создавайте области и элементы один раз. При поступлении очередной свечи получите пакет через `chart.CreateData()`. В одну группу `data.Group(candle.OpenTime)` добавьте свечу и значение `(double)candle.TotalVolume` для элемента `volume`. Передайте пакет в `chart.Draw(data)`. Для истории можно собрать в пакет несколько групп. Так цена и столбец объёма окажутся на одной временной отметке.

## Как настроить отображение

- `ShowLegend` управляет легендой. `CrossHair` включает перекрестие, а `CrossHairAxisLabels` — подписи его координат на осях.
- `IsAutoScroll` сдвигает окно вслед за новыми данными. `IsAutoRange` управляет автоматическим подбором диапазона по оси времени. Для просмотра уже загруженной истории можно отключить автопрокрутку.
- `ShowOverview` включает полосу предварительного просмотра. На снимке она выключена.
- `Reset` принимает коллекцию элементов, у которых нужно очистить данные. При смене инструмента очистите связанные серии и сбросьте состояние рассчитанных индикаторов.

Регистрацию осей, индикаторов, заявок и сделок можно посмотреть в `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs`. В WPF для построения графика доступны [Chart](xref:StockSharp.Xaml.Charting.Chart) и [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel). Для браузера см. [графики на JavaScript](../javascript_ui/charts.md).
