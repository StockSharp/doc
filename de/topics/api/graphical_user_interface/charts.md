# Diagramme

Mit `StockSharp.Xaml.Charting.Controls.ChartPanel` zeigen Sie Kerzen, Indikatoren und Zeichenwerkzeuge in einer Avalonia-Desktopanwendung an. Links neben dem Diagramm befindet sich eine senkrechte Symbolleiste. Über die Schnittstelle [IChart](xref:StockSharp.Charting.IChart) greifen Sie im Code auf Diagrammbereiche und Datenreihen zu.

![Fünf-Minuten-Kerzen für AAPL und SMA 20 oben, Volumen unten](../../../images/gui-chart-elements.png)

Der Screenshot zeigt drei Datenreihen in zwei Bereichen. Kurs und gleitender Durchschnitt haben dieselbe Skala. Für das Volumen gibt es einen eigenen Bereich mit separater vertikaler Skala, da es eine andere Einheit hat. Ziehen Sie die Trennlinie, um die Bereiche zu vergrößern oder zu verkleinern. Mit dem Kontrollkästchen in der Legende blenden Sie die jeweilige Datenreihe ein oder aus.

## Darstellung wählen

| Aufgabe | Was zu verwenden |
|---|---|
| Eröffnungs-, Höchst-, Tiefst- und Schlusskurs des Intervalls anzeigen | [Kerzendiagramm](charts/candle_chart.md) |
| Ein Indikator überlagern, eine Fläche hinzufügen oder die Preisanzeige ändern | [Chartpanel](charts/candle_chart_panel.md) |
| Eine Bereiche hervheben oder eine Trendlinie zeichnen | [Anmerkungen](charts/annotations.md) |
| Lesen Sie das Volumen auf jeder Preisstufe innerhalb einer Kerze | [Box-Diagramm](charts/box_chart.md) |
| Vergleichen Sie die Verteilung des Volumens über Preisebenen in benachbarten Kerzen | [Cluster](charts/cluster_chart.md) |
| Entwicklung des Strategieergebnisses verfolgen | [Kapitalkurve](charts/equity_curve_chart.md) |
| Vergleichen Sie den Wert einer Optionsposition bei unterschiedlichen Grundpreisen | [Positionsdiagramm](options/position_chart.md) |

## Diagrammbereiche und Datenreihen

Ein [IChartArea](xref:StockSharp.Charting.IChartArea) definiert einen Bereich des Diagramms sowie seine Achsen. Ein [IChartElement](xref:StockSharp.Charting.IChartElement) bestimmt, wie eine Serie dargestellt wird. Rufen Sie `CreateArea` auf, um den Bereich zu erstellen, `AddArea`, um ihn dem Diagramm hinzuzufügen, und `AddElement`, um jedes Element anzuhängen.

Um das Volumen unter einem bestehenden Preissbereich anzuzeigen, weisen Sie beide Bereiche den gleichen `GroupId` zu. Verwenden Sie dazu ein Linienelement mit dem `Histogram`-Stil für das Volumen.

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
        area.Title = "Volumen";
        chart.AddArea(area);

        var volume = chart.CreateLineElement();
        volume.FullTitle = "Volumen";
        volume.Style = DrawStyles.Histogram;
        chart.AddElement(area, volume);
        return volume;
    }
}
```

Erstellen Sie die Bereiche und Elemente einmal. Für jede neue Kerze rufen Sie `chart.CreateData()` auf, um eine Batch zu erstellen. Fügen Sie die Kerze und den Wert `(double)candle.TotalVolume` für das Element `volume` zur gleichen Gruppe `data.Group(candle.OpenTime)` hinzu. Übergeben Sie den Batch an `chart.Draw(data)`. Für historische Daten können mehrere Gruppen in einem Batch enthalten sein. Jeder Volumenstab wird mit seiner Kerze ausgerichtet.

## Darstellung anpassen

- `ShowLegend` steuert die Legende. `CrossHair` aktiviert das Kreuzhaar und `CrossHairAxisLabels` zeigt seine Koordinaten auf den Achsen an.
- `IsAutoScroll` scrollt das Fenster bei neuen Daten. `IsAutoRange` steuert die automatische Auswahl des Zeitbereichs. Um bereits geladene Historie anzuzeigen, können Sie das Automatikscrollen deaktivieren.
- `ShowOverview` zeigt das Übersichtsband an. Es ist in dem Screenshot ausgeschaltet.
- `Reset` nimmt eine Sammlung von Elementen entgegen, deren Daten gelöscht werden müssen. Bei Wechseln von Instrumenten werden die zugehörigen Serien gelöscht und der Zustand der berechneten Indikatoren wird zurückgesetzt.

Siehe `Samples/Avalonia/ChartingSample.Avalonia/TradingChartScenario.cs` für ein Beispiel zur Konfiguration von Achsen, Indikatoren, Orders und Handelsaktionen. WPF bietet [Chart](xref:StockSharp.Xaml.Charting.Chart) und [ChartPanel](xref:StockSharp.Xaml.Charting.ChartPanel). Für Webanwendungen siehe [JavaScript-Diagramme](../javascript_ui/charts.md).
