# Diagramm für Optionspositionen

Das `OptionPositionChart` in Avalonia zeigt, wie ein ausgewählter Positionswert bei verschiedenen Preisen des zugrundeliegenden Vermögenswerts verändert wird. Die horizontale Achse stellt den Preis des zugrundeliegenden Vermögenswerts dar, während die vertikale Achse den berechneten Wert darstellt. Zwei Linien ermöglichen das Vergleichen der aktuellen Bewertung mit der Bewertung am Verfallstermin.

![Aktueller Wert in Blau und Wert am Verfallstag in Orange bei Basiswertkursen von 150 bis 210](../../../../images/option-volatility-smile.png)

Der Screenshot verwendet Beispiel-Daten. Bei `180` verläuft die blaue Kurve durch `−4,5` und die orangefarbene Kurve durch `−8`. Die Legende zeigt die Werte an der rechten Kante des Diagramms, wo der unterliegende Preis `210` beträgt. Dieses Beispiel zeigt vorberechnete Werte. Um sie für ein Portfolio zu berechnen, verwenden Sie ein Positionsmodell.

## Diagramm aus der Abbildung nachbilden

Fügen Sie einen Komponente aus dem Namespace `StockSharp.Xaml.Charting.Specialized` hinzu. Die Eigenschaft `ShowExpiration` aktiviert die zweite Linie.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:charts="using:StockSharp.Xaml.Charting.Specialized"
             x:Class="Guide.OptionView">
    <charts:OptionPositionChart x:Name="PositionChart" ShowExpiration="True" />
</UserControl>
```

Für jeden Preis wird der `OptionPositionValuePoint` ausgefüllt. Im Konstruktor werden der Preis, der aktuelle Wert und der Wert am Ablaufdatum übergeben. Die Methode `SetValues` ersetzt die vorherigen Punkte und wählt eine Skala für den gesamten Bereich aus.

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

## Werte mit einem Preismodell berechnen

Um Delta zu plotten, geben Sie ein konfiguriertes [Options-Portfolio-Modell](xref:StockSharp.Algo.Derivatives.BasketBlackScholes), einen positiven Grundpreis und zwei UTC-Zeitstempel an die Methode `ShowDelta`. Das Grundinstrument muss eine positive Tickgröße aufweisen. `Refresh` verwendet diese Einheit, um Punkte aus dem Bereich von 80 % bis 120 % des angegebenen Preises zu plotten. Ohne ein Modell wird der Wert nicht neu berechnet.

- `ChartParam` definiert, was auf der vertikalen Achse angezeigt wird. Verfügbar sind premium, delta, gamma, theta, vega und rho. Die Volatilitätsberechnung erfordert premium, daher ist der `IV`-Wert hier nicht verfügbar.
- `ShowSeparated = true` plottet eine separate Serie für jede Modell in `Model.InnerModels`. Verwenden Sie `false`, um die kombinierte Position anzuzeigen.
- Nach Preisänderungen, Änderungen der Modellparameter oder einer Positionsumsetzung rufen Sie `Refresh` erneut mit den aktuellen Daten auf. Um den Preis auf einem bereits konstruierten Diagramm zu markieren, verwenden Sie `UpdateAssetPriceAnnotation`.

Das WPF-Beispiel unter `Samples/06_Strategies/09_LiveOptionsQuoting` zeigt ein [Positionsdiagramm](xref:StockSharp.Xaml.Charting.OptionPositionChart) und ein separates Diagramm für das Volatilitätslächeln.

Siehe auch [Volatilitätspreisgabe](../../options/volatility_trading.md).
