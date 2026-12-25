# Aufträge

Die Komponente **Aufträge** ist eine Tabelle mit Aufträgen, die vollständige Informationen über alle Aufträge anzeigt.

Über der Tabelle befinden sich zwei Schaltflächen: **Abbrechen** storniert den ausgewählten Auftrag, **Alle Orders stornieren** alle aktiven. Daneben befindet sich eine Liste, welche Aufträge in der Tabelle angezeigt werden: alle, aktive, ausgeführte oder abgelehnte.

![Panel der Aufträge im Terminal](../../../../images/terminal-orders-00.png)

Wenn Sie mit der rechten Maustaste auf einen Auftrag klicken, erscheint ein Panel, über das Sie einen neuen Auftrag registrieren, den ausgewählten Auftrag stornieren oder ändern können.

![Terminal Schnellstart 04](../../../../images/terminal-quick-start-04.png)

Wenn Sie auf die Schaltfläche **Orderregistrierung** klicken, erscheint ein Fenster. Um eine neue Order zu registrieren, füllen Sie es aus und klicken Sie auf **Senden**.

![Terminal Auftragsfenster 01](../../../../images/terminal-order-panel-01.png)

Wenn Sie auf die Schaltfläche **Order ändern** klicken, erscheint ein Fenster. Um die Order zu ändern, nehmen Sie die erforderlichen Änderungen vor und klicken Sie auf **Senden**.

![Terminal Auftragsfenster 02](../../../../images/terminal-order-panel-02.png)

## Wohin ist die Order gegangen?

Nach dem Entfernen der Order wechseln Sie den Filter von aktiven Orders auf alle und finden die Zeile nach Nummer. Prüfen Sie den Status, die ursprüngliche Menge und den verbleibenden Betrag. Öffnen Sie [Ausführungen](trades.md) und suchen Sie die Ausführungen für die gleiche Order. Eine vollständig ausgeführte Order und die gekündigte Order verschwinden beide aus der Liste der aktiven Orders, aber sie verändern ihre Position unterschiedlich.

Für eine Massenabbreitung werden Instrument und Portfolio vorausgefixt. Nach Erhalt der Antwort werden alle ursprünglichen Zeilen, einschließlich der Orders, die teilweise ausgeführt wurden, überprüft.

## Empfohlene Inhalte

[Ausführungen](../../../designer/user_interface/components/trades.md)
