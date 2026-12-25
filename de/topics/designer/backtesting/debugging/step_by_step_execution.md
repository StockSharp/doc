# Schrittweise Ausführung

Um die schrittweise Ausführung zu starten, setzen Sie einen Haltepunkt auf das Element, bei dem die Ausführung zuerst anhalten soll. Nachdem [Designer](../../../designer.md) an diesem Element angehalten hat, klicken Sie auf die Schaltfläche ![Designer Fehlersuche 03](../../../../images/designer-debug-03.png)**Nächstes Element**. Designer wechselt von einem Element zum nächsten und zeigt Schritt für Schritt, wie die Strategie ausgeführt wird.

Um in ein **Zusammengesetztes Element** hineinzugehen, warten Sie, bis die schrittweise Ausführung dieses Element erreicht, und klicken Sie dann auf ![Designer Fehlersuche 04](../../../../images/designer-debug-04.png)**Schritt hinein**. Der nächste Schritt wird innerhalb des **Zusammengesetztes Element** ausgeführt. Um das **Zusammengesetztes Element** zu verlassen, klicken Sie auf ![Designer Fehlersuche 05](../../../../images/designer-debug-05.png)**Schritt heraus**.

## Prüfen Sie, wie das Diagramm verzweigt

Ein Breakpoint auf die Ausgabe des Kerzenquellverbindungs, der an beide SMAs angeschlossen ist, einstellen. Sobald die Ausführung pausiert, prüfen Sie, welcher Block hervorgehoben ist. Ein Schritt vornehmen und beobachten Sie, wie die Ausführung zum Indikator übergeht.

![Ein Schritt von der Kerzenausgabe zur SMA 10](../../../../images/designer-step-to-indicator.png)

Bleiben Sie schrittweise weitergehen, bis Sie den zweiten Zweig ausführen sehen. Die Empfang von einer Kerze bedeutet nicht unbedingt, dass der Indikator bereit ist. Zum Beispiel benötigt ein SMA 80 80 Werte für ein vollständiges Fenster.

## Prüfen Sie die Auswertungsreihenfolge

Beim Breakpoint notieren Sie sowohl die Preise als auch das Vergleichsergebnis. Fahren Sie einen Schritt voran und überprüfen Sie, welches Eingabesignal das Ergebnis erhalten hat. Im nächsten Mal, wenn Sie den Breakpoint erreichen, vergleichen Sie den Kerzetimestamp mit dem vorherigen. Mehrere Schritte können dieselbe Kerze verarbeiten.

## Empfohlene Inhalte

[Optimierung](../../optimization/brute_force.md)
