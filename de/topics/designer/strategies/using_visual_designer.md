# Arbeiten mit Blöcken

## Wie man den ersten Zweig erstellt

Suchen Sie im Palette nach **Kerzen** und verschieben Sie den Block auf das Canvas. Fügen Sie einen **Indikator** hinzu, wählen Sie seine Art und Periode. Verbinden Sie die Ausgabe der Kerze mit dem Eingang des Indikators. Bewegen Sie den Mauszeiger über jede Verbindung und überprüfen Sie die Typen. Zur Überprüfung ist es nicht notwendig, Handelsbefehle zu verbinden.

![Kerzenausgang und Indikatoreingang auf der Zeichenfläche](../../../images/designer-palette-connection.png)

Die Verwendung von Blöcken erfordert keine Programmierkenntnisse. Beim Erstellen einer Strategie werden Blöcke und Verbindungen (Linien) kombiniert, sodass der gesamte Ablauf visuell dargestellt wird.

Sie können eine neue Strategie hinzufügen, indem Sie auf der Registerkarte **Allgemein** die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../images/designer-panel-circuits-01-button.png) drücken und **Strategie** auswählen. Alternativ klicken Sie mit der rechten Maustaste auf den Ordner **Backtest** im Panel **Schema** und drücken im Dropdown-Menü die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../images/designer-panel-circuits-01-button.png):

![Designer Erstellung einer Strategie 00](../../../images/designer-creation-of-strategy-00.png)

Nach dem Drücken der Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../images/designer-panel-circuits-01-button.png) erscheint ein Fenster mit der Auswahl des Inhaltstyps, auf dessen Basis die Strategie erstellt werden soll:

![Designer Erstellung einer Strategie 02](../../../images/designer-creation-of-strategy-02.png)

Um eine Strategie aus Blöcken zu erstellen, müssen Sie die Registerkarte **Schema** auswählen. Sie können auch eine Vorlage auswählen, die als Anfangsschema verwendet wird.

Nach dem Drücken von **OK** erscheint eine neue Strategie im Ordner **Backtest** des Panels **Schema**. Im Arbeitsbereich erscheint ein neuer Tab mit der Strategie, und beim Wechsel dorthin wird automatisch die Registerkarte **Backtest** im Menüband geöffnet. Im Panel **Schema** öffnet ein Rechtsklick auf die Strategie ein Menü, mit dem Sie die Strategie unter anderem umbenennen können.

![Designer Erstellung einer Strategie 01](../../../images/designer-creation-of-strategy-01.png)

Der Strategietab besteht aus dem Panel **Schema** ([Strategie-Designer](using_visual_designer/diagram_panel.md)) sowie weiteren Tabs, die die [grafischen Komponenten](../user_interface/components.md) der Strategie darstellen und zur Anzeige der Testergebnisse der im Bereich **Schema** erstellten Strategie erforderlich sind. Detaillierte Informationen zum Strategietest finden Sie im Abschnitt [Rücktestbeispiel](../backtesting/getting_started.md).

## Zwei Indikatoren an eine Datenquelle verbinden

Auf einem neuen Blatt fügen Sie **Kerzen** und zwei Instanzen von **Indikator** hinzu. Für jede Instanz wählen Sie SMA aus. Legen Sie die Perioden auf 10 und 80 fest. Zeichnen Sie eine separate Verbindung vom Ausgang einer Kerze an das Eingangselement jedes Indikators. Der zweite gleitende Durchschnitt sollte auf derselben Kerze berechnet werden, daher verbinden Sie das Eingangselement des zweiten SMA nicht mit dem Ausgang der ersten Kerze.

![Getrennte Verbindungen von m5 zu SMA 10 und SMA 80](../../../images/designer-sma-shared-candle.png)

Wählen Sie die beiden Indikatoren nacheinander aus und überprüfen Sie die Perioden in ihren Eigenschaften. Prüfen Sie [die Kerze-Übertragung schrittweise](../backtesting/debugging/step_by_step_execution.md). Wenn die Indikatoren freie Ausgaben haben, überprüft dieses Diagramm die Berechnungen und legt keine Aufträge fest.

## Siehe auch

[Strategie-Designer](using_visual_designer/diagram_panel.md)
