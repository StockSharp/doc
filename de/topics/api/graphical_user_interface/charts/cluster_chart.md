# Cluster-Chart

Der `ClusterProfile`-Modus zeigt das Volumenprofil innerhalb jeder Kerze. Je breiter der Band, desto höher ist das Volumen der Transaktionen auf einem bestimmten Preisniveau. Durch die Betrachtung der Positionen der breitesten Bänder in benachbarten Kernen kann man verfolgen, wie sich der Preis des maximalen Volumens verändert.

![Volumenverteilung in Fünf-Minuten-Kerzen mit blauem Rahmen um die Preisstufe mit dem größten Volumen](../../../../images/gui-cluster-chart.png)

Der blaue Umrandung markiert das Preilevel mit dem höchsten Volumen in jeder Kerze. In der Spalte 14:15 umgibt sie den Wert 628. Das [Box-Diagramm](box_chart.md) hebt dieses Level mit einem füllenden Bereich hervor. Beide Ansichten verwenden die gleichen Daten.

## In Avalonia zur Clusteransicht wechseln

Wählen Sie den Cluster-Ansicht im oberen Bereich der linken Werkzeugleiste. Im Code wird `SelectedCandleStyle` nach dem Hinzufügen der Kerzenreihe festgelegt. Im Screenshot sind 12 Kerzen dargestellt, damit die Zahlen leicht lesbar sind.

```cs
using StockSharp.Charting;
using StockSharp.Xaml.Charting.Controls;

namespace Guide;

public static class ClusterChartExample
{
    public static void Configure(ChartPanel panel)
    {
        panel.SelectedCandleStyle = ChartCandleDrawStyles.ClusterProfile;
        panel.Chart.VisibleCandleCount = 12;
    }
}
```

Um nur eine der mehreren Serien im Panel zu ändern, legen Sie ihren `DrawStyle = ChartCandleDrawStyles.ClusterProfile` fest. Passen Sie das Erscheinungsbild an das [IChartCandleElement](xref:StockSharp.Charting.IChartCandleElement).

| Eigenschaft | Was ändert sich |
|---|---|
| `ClusterLineColor` | Farbe der Grenze des Cluster-Bereichs |
| `ClusterTextColor` | Farbe der Volumenbeschriftung |
| `ClusterColor` | Farbe des neutralen Teils des Profils |
| `ClusterMaxColor` | Die Betonung des Levels mit dem höchsten Volumen |

## Eingangsdaten prüfen

Jede Kerze benötigt [Preisniveaus](xref:StockSharp.Messages.CandleMessage.PriceLevels). Übergeben Sie die Kerzenmitteilung mit ihren Niveaus an das Diagramm. Preise und der Gesamtvolume für das Intervall allein liefern nicht genügend Informationen, um die Bänder zu zeichnen.

Um die Verteilung nach Richtung zu sehen, prüfen Sie `BuyVolume` und `SellVolume` auf jeder Ebene. Wenn die Quelle nur das Gesamtvolumen bereitstellt, ist es unmöglich, es in Kauf- und Verkaufsvolumen zu teilen.

[Wie man das Volumen nach Levels anfordert](box_chart.md) · [Wie man eine Kerzenkette hinzufügt](candle_chart.md)
