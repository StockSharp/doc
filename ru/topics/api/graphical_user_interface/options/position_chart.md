# График позиции по опционам

`OptionPositionChart` в Avalonia показывает, как меняется выбранный показатель позиции при разных ценах базового актива. По горизонтали отложена цена базового актива, по вертикали — рассчитанное значение. Две линии позволяют сравнить текущую оценку и оценку на дату экспирации.

![Синяя линия текущей оценки и оранжевая линия на дату экспирации при цене базового актива от 150 до 210](../../../../images/option-volatility-smile.png)

На снимке показаны учебные данные. При цене `180` синяя линия проходит через значение `−4,5`, а оранжевая — через `−8`. В легенде указаны значения на правой границе графика, при цене `210`. Это пример отображения готовых чисел. Для расчёта по портфелю понадобится модель позиции.

## Как повторить пример со снимка

Добавьте компонент из пространства имён `StockSharp.Xaml.Charting.Specialized`. Свойство `ShowExpiration` включает вторую линию.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

Для каждой цены заполните `OptionPositionValuePoint`. В конструктор передаются цена, текущее значение и значение на дату экспирации. Метод `SetValues` заменяет предыдущие точки и подбирает масштаб для всего диапазона.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.Algo.Derivatives;
using StockSharp.Xaml.Charting.Specialized;

namespace Guide;

public partial class OptionView : UserControl
{
    public OptionView()
    {
        InitializeComponent();
        var points = new List<OptionPositionValuePoint>();

        for (decimal price = 150; price <= 210; price += 2)
        {
            var distance = price - 180m;
            var current = distance * distance / 26m - 4.5m;
            var atExpiry = Math.Abs(distance) - 8m;
            points.Add(new OptionPositionValuePoint(price, current, atExpiry));
        }

        PositionChart.SetValues(points);
    }

    public void ShowDelta(BasketBlackScholes model, decimal assetPrice,
        DateTime currentTimeUtc, DateTime expirationUtc)
    {
        PositionChart.Model = model;
        PositionChart.ChartParam = BlackScholesGreeks.Delta;
        PositionChart.Refresh(assetPrice, currentTimeUtc, expirationUtc);
    }
}
```

## Расчёт по модели

Чтобы перейти от учебных кривых к дельте, передайте в `ShowDelta` настроенную [модель портфеля опционов](xref:StockSharp.Algo.Derivatives.BasketBlackScholes), положительную цену базового актива и два момента времени в UTC. Для базового актива нужен положительный шаг цены. Метод `Refresh` строит точки в диапазоне от 80 до 120 % переданной цены с этим шагом. Без назначенной модели метод ничего не пересчитывает.

- `ChartParam` определяет, что показывать по вертикали. Доступны премия, дельта, гамма, тета, вега и ро. Для расчёта подразумеваемой волатильности нужна премия, поэтому значение `IV` здесь недоступно.
- `ShowSeparated = true` выводит отдельные серии для моделей из `Model.InnerModels`. Установите `false` для суммарной позиции.
- После изменения цены, параметров модели или состава позиции снова вызовите `Refresh` с актуальными данными. Для отметки цены на уже построенном графике есть `UpdateAssetPriceAnnotation`.

Для WPF в `Samples/06_Strategies/09_LiveOptionsQuoting` показаны [график позиции](xref:StockSharp.Xaml.Charting.OptionPositionChart) и отдельный график улыбки волатильности.

См. также [котирование по волатильности](../../options/volatility_trading.md).
