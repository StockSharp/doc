# Chart

Die Komponente **Diagramm** enthält alle Würfel **Diagrammbereich**, die in der Strategie vorhanden sind. Wenn die Strategie zum Beispiel zwei Würfel **Diagrammbereich** verwendet, werden in der Komponente **Diagramm** zwei Charts angezeigt, wie in der Abbildung.

![Designer Grafik-Panel 04](../../../../images/designer-panel-graphics-04.png)

In der oberen linken Ecke jedes Charts werden alle grafischen Elemente angezeigt, die dem Chart hinzugefügt wurden. Wenn Sie das Kontrollkästchen beim grafischen Element deaktivieren, wird das Element ausgeblendet. Ein Klick auf das Zahnradsymbol öffnet die Einstellungen für das grafische Element. Außerdem können Sie das grafische Element in den Eigenschaften des Würfels [Chart](../../strategies/using_visual_designer/elements/common/chart.md) einrichten.

![Einstellungen der Kerzenserie](../../../../images/designer-candle-series-settings.png)

## Kursdarstellung auswählen

Öffnen Sie die Stilauswahl in der Werkzeugleiste. Kerzen und OHLC-Balken zeigen alle vier Kurse einer Periode. Mit einer Schlusskurslinie vergleichen Sie Schlusskurse ohne Kerzendochte. Weitere Linien zeigen Eröffnung, Hoch oder Tief. Auch Flächencharts und Point-and-Figure-Charts stehen zur Wahl.

![Clusterprofil der Kerzen](../../../../images/designer-cluster-profile.png)

Bei Box-Chart-Kerzen kann zusätzlich gruppiert werden; die Gruppierungsreihenfolge wird in den Feldern für den Multiplikator des 2. Zeitrahmens und den Multiplikator des 3. Zeitrahmens festgelegt.

![Box-Chart mit gruppierten Kerzen](../../../../images/designer-box-chart.png)

Die Schaltfläche **Zwischenablage (als Bild)** auf der Schaltflächenleiste kopiert das Bild des Charts, damit Sie es in eine Nachricht oder ein Dokument einfügen können. Ein Rechtsklick auf die Schaltflächenleiste selbst öffnet die Liste ihrer Schaltflächen: Ein deaktiviertes Kontrollkästchen blendet die Schaltfläche aus, ein aktiviertes blendet sie wieder ein; welche Schaltflächen angezeigt werden, wird zusammen mit dem Chart gespeichert. Das Einstellungsfenster des Charts, das Fadenkreuz und die Tasten zum Scrollen und Zoomen sind im Abschnitt [Chart](../../../terminal/user_interface/components/chart.md) des Terminals beschrieben.

## Kursbewegung einzeichnen

Um einen Einstieg nach dem Durchlauf zu prüfen, markieren Sie mit den Zeichenwerkzeugen Einstieg, Risiko und Ziel. Der [Leitfaden zum Chart](../../../terminal/user_interface/components/chart.md) erklärt Kanäle, Fibonacci-Niveaus, Positionen und die Bearbeitung von Zeichnungen.

Nach einem Test mit historischen Daten können Sie Zeichnungen hinzufügen und verschieben. Ein Doppelklick auf eine Zeichnung öffnet ihre Einstellungen. Beim Start eines neuen Tests mit historischen Daten werden die bisherigen Zeichnungen entfernt.

Öffnen Sie im Ergebnischart links das Formenmenü. Wählen Sie ABCD und markieren Sie vier Wendepunkte. Mit dem Stift können Sie einen Einstieg einkreisen und mit dem Marker einen Teil der Bewegung hervorheben.

[Werkzeugleiste und Zeichenwerkzeuge](../../../api/graphical_user_interface/charts/candle_chart_panel.md)

![Designer Grafikelement 03](../../../../images/designer-schedule-03.png)

## Ein Signal in zwei Chartbereichen überprüfen

Verschieben Sie den Oszillator in einen separaten Bereich und verbinden Sie ihn mit dem gleichen Kerzenstrom. Weisen Sie unterschiedliche Linienfarben und Serie-Namen zu. Ziehen Sie den Bereichsdivider, um die Höhe des Oszillators zu erhöhen. Ziehen Sie die Preisskala, um die Achsenskala zu verändern.

Setzen Sie den Kerzenzeiger und vergleichen Sie die Uhrzeit in der Legende mit der Handelsliste. Im Beispiel fällt der Kauf um 18:26 für 324,91 in das fünfminütige Kerzenintervall, das um 18:25 beginnt. Wenn der Marker die Linie schließt, verstecken Sie vorübergehend die Serie in der Legende.

![Kerzen, gleitende Durchschnitte und Ausführungen im Chart](../../../../images/designer-signal-chart.png)

## Empfohlene Inhalte

[Aufträge](orders.md)
