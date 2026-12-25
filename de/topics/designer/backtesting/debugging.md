# Debugging

Für Strategien in C#, F# und Python siehe [Quellcode debuggen](../strategies/using_code/editor.md). Im Folgenden geht es um die Fehlersuche in visuellen Strategien.

Beim Strategietesting muss häufig geprüft werden, welche Daten am Eingang eines bestimmten Würfels ankommen oder an seinem Ausgang weitergegeben werden. Dafür bietet der [Designer](../../designer.md) den **Debugger**.

![Designer Fehlersuche 00](../../../images/designer-debug-00.png)

Die Befehle zum Debuggen finden Sie auf der Symbolleiste über der Zeichenfläche. Mit **F9** setzen Sie einen Haltepunkt, mit **F10** wechseln Sie zum nächsten Element, mit **F11** springen Sie in ein zusammengesetztes Element und mit **Shift+F11** wieder heraus. Klicken Sie mit der rechten Maustaste auf einen Anschluss, um dort einen Haltepunkt zu setzen oder zu entfernen. Nach einer Pause setzen Sie den Test auf der Registerkarte **Rücktest** mit **Fortfahren** (**F5**) fort.

Die Schaltflächen des Debuggers:

- ![Designer Fehlersuche 01](../../../images/designer-debug-01.png)**Haltepunkt hinzufügen** - fügt dem ausgewählten Element einen Haltepunkt hinzu. Elemente, für die ein Haltepunkt hinzugefügt wurde, werden mit einem roten Rahmen markiert.
- ![Designer Fehlersuche 02](../../../images/designer-debug-02.png)**Haltepunkt löschen** - löscht einen Haltepunkt.
- ![Designer Fehlersuche 03](../../../images/designer-debug-03.png)**Nächstes Element** - wechselt beim Auslösen des Haltepunkts zum nächsten Element des Schemas.
- **Schritt zum Ausgang** - wechselt beim Auslösen des Haltepunkts zum Ausgang des aktuellen Elements und wird verwendet, um die am Elementausgang übergebenen Werte zu prüfen.
- ![Designer Fehlersuche 04](../../../images/designer-debug-04.png)**Schritt hinein** - wechselt beim Auslösen des Haltepunkts in das zusammengesetzte Element. Öffnet automatisch das Schema des zusammengesetzten Elements und hält an dem Element an, an das die Daten zuerst übertragen werden.
- ![Designer Fehlersuche 05](../../../images/designer-debug-05.png)**Schritt heraus** - verlässt beim Auslösen des Haltepunkts, wenn sich die Ausführung innerhalb eines zusammengesetzten Elements befindet, eine Ebene nach oben zu der Stelle, an der das geöffnete zusammengesetzte Element verwendet wird.
- ![Designer debugging 06](../../../images/designer-debug-06.png) **Fortfahren** – fortsetzt die Ausführung bis zum nächsten Breakpoint. Bis zum Start des Rücktests wird **Start** anstelle davon angezeigt.

## Finden Sie den fehlerhaften Zweig

Beginnen Sie am Ausgang des Kerzenblocks. Prüfen Sie Zeitstempel und Instrument. Notieren Sie die Werte am oberen und unteren Eingang des Vergleichsblocks und rechnen Sie das Ergebnis von Hand nach. Löst die Bedingung in der falschen Richtung aus, prüfen Sie die Reihenfolge der Anschlüsse.

Die Berechnung pausieren, den Ast korrigieren und den gleichen Zeitraum erneut starten. Der **Fortfahren**-Befehl nach einer Pausierung behält die gesammelten Daten des aktuellen Rücktests bei.

![Kerzenwert am Haltepunkt im Diagramm](../../../images/designer-debug-socket.png)

## Empfohlene Inhalte

[Haltepunkte](debugging/break_points.md)
