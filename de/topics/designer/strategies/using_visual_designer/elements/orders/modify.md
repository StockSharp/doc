# Ein Order ersetzen

![Designer Anwendungen verschieben 00](../../../../../../images/designer-moving-applications-00.png)

Dieser Block wird verwendet, um eine Order für ein Instrument zu ändern.

### Eingehende Anschlüsse

- **Auslöser** - das Signal, das bestimmt, wann eine Order verschoben wird.
- **Auftrag** - die Order, die geändert wird.
- **Preis** - numerischer Wert des neuen Preises.
- **Volumen** - numerischer Wert des neuen Volumens.

### Ausgehende Anschlüsse

- **Auftrag** - die geänderte Order, die verwendet werden kann, um über das Element **Transaktionen nach Auftrag** Transaktionen dafür zu erhalten und sie mit dem Block **Diagrammbereich** im Chart anzuzeigen.
- **Fehler** - ein Fehler beim Verschieben der Order.
- **Ausführung** - der Trade für die platzierte Order.

Parameter

- **Nullpreis** - ein Preis von null registriert eine Market-Order.

## Preis und verbleibende Menge ändern

In der Palette finden Sie **Order-Neuregistrierung**. Senden Sie die ursprüngliche aktive Order und einen neue Preis. Zunächst pausieren Sie die Ausführung und überprüfen Sie die verbleibende Menge. Nach Erhalt der Antwort vergleichen Sie den Zustand der alten Order mit den Parametern der neuen Order. Wenn die ursprüngliche Order bereits vor dem Eingang des Befehls vollständig ausgeführt wurde, ist keine weitere Handlung erforderlich.

In einem separaten Szenario wird ein neues Volumen von 2 und ein Preis von 330 festgelegt. Überprüfen Sie die Ordernummer und den tatsächlichen Preis Ihrer eigenen Handelsaktion. Die Unterstützung für die Änderung einer Transaktion hängt von der Verbindung und dem Abschnitt ab.

![Ursprünglicher Auftrag und neuer Limitpreis im Diagramm](../../../../../../images/designer-replace-order.png)

## Siehe auch

[Orderstornierung](cancel.md)
