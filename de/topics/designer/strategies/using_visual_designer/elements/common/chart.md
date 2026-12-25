# Chart

![Designer Grafik-Panel 00](../../../../../../images/designer-panel-graphics-00.png)

Der Würfel **Chartpanel** übergibt Daten an einen Bereich des Panels [Chart](../../../../user_interface/components/chart.md). Wählen Sie den Würfel aus und öffnen Sie **Erweiterte Einstellungen**. Die Reihen finden Sie unter **Chartelemente**.

Klicken Sie in der Zeile für Kerzen, Indikatoren, Orders oder Trades auf **Hinzufügen** (+). Verbinden Sie die Datenquelle mit dem neuen Eingang des Würfels.

![Eine Reihe hinzufügen](../../../../../../images/designer-panel-graphics-01.png)

Wählen Sie eine Reihe in ihrer Zeile aus und klicken Sie auf **Eigenschaften**. Klicken Sie auf **OK**, um die Änderungen zu übernehmen.

![Einstellungen einer Chartreihe](../../../../../../images/designer-panel-graphics-03.png)

Wählen Sie eine Reihe aus und klicken Sie auf **Entfernen** (×). Der Eingang der Reihe und seine Verbindung werden entfernt.

![Die ausgewählte Reihe entfernen](../../../../../../images/designer-panel-graphics-02.png)

Die Zeilen für die horizontale und die vertikale Richtung zeigen die Anzahl der Achsen. Der Stift (**Bearbeiten**) öffnet die Achsenliste. Der runde Pfeil (**Zurücksetzen**) entfernt die zusätzlichen Achsen und lässt die Standardachse stehen.

![Designer Grafik-Panel 04](../../../../../../images/designer-panel-graphics-04.png)

Das Panel [Chart](../../../../user_interface/components/chart.md) zeigt alle Daten an, die in den Würfeln **Diagrammbereich** empfangen wurden. Für unterschiedliche Kerzenserien müssen unterschiedliche Würfel **Diagrammbereich** verwendet werden. Dabei werden die Charts untereinander platziert, aber auf jedem Chart werden nur die entsprechenden grafischen Elemente (Kerzenserie, Indikator, Trades usw.) angezeigt. Das Beispiel zeigt, dass im oberen Chart Kerzen, zwei Indikatoren und Trades angezeigt werden, die vier Eingabeparametern des oberen Würfels entsprechen. Im unteren Chart werden nur Kerzen angezeigt. Weitere Informationen zum Panel [Chart](../../../../user_interface/components/chart.md) finden Sie im Abschnitt [Chart](../../../../user_interface/components/chart.md).

## Wie man die erste Serie verbindet

Im **Chartpanel** fügen Sie eine Kerzenreihe hinzu. Verbinden Sie die Ausgabe **Kerzen** mit dem neu erscheinenden Eingang und öffnen Sie das **Chart**-Komponente. Nach dem Start der Anwendung bewegen Sie den Mauszeiger über eine bestimmte Kerze. In der Legende überprüfen Sie die Werte für Offen, Hoch, Tief, Schließen und Volume gegenüber [den Daten dieses Intervalls](../../schema_samples/display_candles_on_chart.md).

![Zeit, Preise und Volumen in der Kerzenlegende](../../../../../../images/designer-candle-legend.png)

## Empfohlene Inhalte

[Kreuzung](crossing.md)
