# Risikomanagement

Im Panel **Risiken** können Sie Einstellungen zur Risikokontrolle festlegen. Das Panel wird mit dem Eintrag **Ansicht → Risiken** des [Hauptmenüs](ribbon.md) geöffnet.

Um eine **Risikoregel** hinzuzufügen, wählen Sie ihren Typ in der Liste unter der Tabelle aus und klicken auf die Schaltfläche **Regel hinzufügen**. Die Regel erscheint in der Tabelle und rechts ihre Einstellungen: die Auslösebedingung der **Risikoregel** und die Aktion (Positionen schließen, Handel stoppen, Orders stornieren), die ausgeführt wird, wenn die Bedingung eintritt. Unter den Einstellungen wird die Beschreibung der ausgewählten Regel angezeigt. Die Schaltfläche **Regel löschen** löscht die markierten Regeln.

![Terminal Risikoregel](../../../images/terminal-risk-rule.png)

Die Regeln prüft die Verbindung des Terminals — an den Orders, Trades und Portfoliodaten, die über sie laufen. Die Menge der Regeln wird zwischen den Starts des Programms gespeichert.

Die Liste der Risikoregeln und ihre Beschreibung finden Sie im Abschnitt [Risikomanagement](../../designer/user_interface/risk_management.md).

## Den Schwellwert eines Volumenlimits testen

Wählen Sie **Ordervolumen**, setzen Sie es auf 2 und wählen Sie die Aktion **Handel stoppen**. Für die Wiedergabe wird ein isolierter Emulator verwendet. Im Kontrolltest wurde ein lokaler Nachrichtenempfänger hinter dem Risikoadapter platziert. Die Orders wurden nicht an den Handelsplatz gesendet.

![Ordermenge zwei und Aktion zum Anhalten des Handels](../../../images/terminal-risk-order-volume.png)

| Anfrage | Volumen | Was ist im Rücktest passiert |
| ---: | ---: | --- |
| 1 | 1,99 | Die Order wurde der Prüfung erfolgreich durchgeführt |
| 2 | 2,00 | Die Regel wurde ausgelöst und der Adapter hat diese Order abgelehnt |
| 3 | 2,01 | Die Order wurde abgelehnt, während der Block aktiv war |
| 4 | 1,99 | Die Regel hob den Block und die Order hat die Prüfung bestanden |
| 5 | 2,01 | Die Regel wurde erneut ausgelöst und der Adapter hat die Order abgelehnt |

**Der Grenzwert ist eingeschlossen.** In diesem Beispiel erreichten nur die Anfragen 1 und 4 den Empfänger. Bei einem Grenzwert von 2 lehnt der Adapter neue Orders und Änderungen mit einem angegebenen Volumen von mindestens zwei Einheiten ab. Orders lassen sich weiterhin stornieren. Der Wert null deaktiviert die Regel.

Der Block wird beim nächsten gültigen Order aufgenommen, sofern das Handeln nicht durch eine andere Regel eingeschränkt ist. Um Ihre Build zu überprüfen, vergleichen Sie die Nachrichten im [Protokoll](logs.md) mit den Antworten nach Anfragenummer. In älteren Builds könnte der erste Order, der einen Stop ausgelöst hat, übersprungen sein. Prüfen Sie sowohl den ersten Auslöser bei Anfrage 2 als auch die Wiederaktivierung bei Anfrage 5.
