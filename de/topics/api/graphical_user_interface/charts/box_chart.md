# Box-Chart

Im Modus `BoxVolume` erscheint jede Kerze als Spalte aus Zellen. Jede Zelle zeigt das Volumen, das bei einem bestimmten Preis innerhalb des Zeitintervalls gehandelt wurde. Damit können Sie erkennen, welche Preise zum Gesamtvolumen beigetragen haben, das in dem Histogramm unter einem Standardchart dargestellt wird.

![Volumen je Preisstufe in Fünf-Minuten-Kerzen mit blau markierten Höchstwerten](../../../../images/gui-box-chart.png)

Im Kerzenzeitraum 14:15 zeigt die blaue Zelle den höchsten Handelsvolumen auf einem einzelnen Preislevel, 628. Der Profilbereich links der Säulen zeigt die Volumenverteilung je Preis über mehrere Kerzen.

## Box-Modus in Avalonia aktivieren

Öffnen Sie das Menü für die Preisanzeige am oberen Bereich der linken Werkzeugleiste und wählen Sie das Diagramm „Box“. Im Code fügen Sie eine Kerze-Serie vor der Festlegung von `ChartPanel.SelectedCandleStyle` hinzu. Die Einstellung gilt für alle Kerzenreihen im Panel. Um nur eine Reihe zu ändern, verwenden Sie `IChartCandleElement.DrawStyle`.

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

Die Einstellungen `FontColor` und `MaxVolumeColor` bestimmen die Farbe der Beschriftungen sowie die Hervorhebung des maximalen Volumens. `Timeframe2Multiplier` und `Timeframe3Multiplier` geben die Größenverhältnisse der Gruppen gegenüber dem ursprünglichen Zeitrahmen an. Zum Beispiel entspricht ein Multiplikator von `3` für fünfminütige Kerzen einer 15-minütigen Gruppe. Die Farben der Gruppen werden über `Timeframe2Color`, `Timeframe2FrameColor` und `Timeframe3Color` definiert.

Bei der Aktivierung von `ShowHorizontalVolumes` wird `LocalHorizontalVolumes` aktiviert, um das Seitenprofil ausschließlich aus sichtbaren Kerzen zu berechnen. Deaktivieren Sie die letzte Einstellung, um alle geladenen Kerzen zu berücksichtigen.

## Erforderliche Daten

Das Diagramm zeigt [CandleMessage.PriceLevels](xref:StockSharp.Messages.CandleMessage.PriceLevels). Jeder Level weist einen Preis `Price`, eine Gesamtvolumen `TotalVolume` sowie ein Kauf- und Verkaufsvolumen `BuyVolume` und `SellVolume` auf. Zum Beispiel ergibt sich bei Orders durch Käufer mit einem Volumen von 400 Einheiten und Orders durch Verkäufer mit einem Volumen von 228 Einheiten ein Gesamtvolumen des Levels in Höhe von 628.

Beim Erstellen von Kerzen aus Handelsaktionen legen Sie `subscription.MarketData.IsCalcVolumeProfile = true` **vor** dem Aufruf von `Subscribe` fest. Wenn die Quelle fertige Kerzen bereitstellt, prüfen Sie, dass sie `PriceLevels` befüllt. OHLC-Werte und das Gesamtvolumen allein reichen nicht aus, um das Volumenprofil einer Kerze wiederherzustellen.

Wenn die Bezeichnung „keine Daten“ sichtbar ist, prüfen Sie zunächst die Eingabewerte der Kerzen. Falls Zellen vorhanden sind, aber die Zahlen nicht passen, erhöhen Sie die Skalierung oder verringern Sie `VisibleCandleCount`.

Siehe auch [Kerzeübertragung an das Diagramm](candle_chart.md) und [clusterierte Darstellung](cluster_chart.md).
