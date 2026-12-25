# P&L-Strategie

![P&L-Strategie Bildschirmfoto](../../../../../../images/designer-strategypnldiagramelement-00.png)

Das Element stellt P/L-Informationen der Strategie bereit.

## Ausgehende Anschlüsse

- **P/L nicht realisiert** – numerischer Wert des nicht realisierten Gewinns/Verlusts.
- **P/L realisiert** – numerischer Wert des realisierten Gewinns/Verlusts.
- **Provisionsgebühr** – numerischer Wert der Kommissionsgebühr.

## Wie drei Ergebnisse zu überprüfen

Setzen Sie Haltepunkte an den Ausgängen für realisiertes Ergebnis, nicht realisiertes Ergebnis und Provision. Vergleichen Sie bei offener Position die Wertänderung mit dem Kurs des Instruments. Sobald die Position vollständig geschlossen ist, geht der nicht realisierte Anteil auf null zurück.

Um das Gesamtergebnis zu überprüfen, addieren Sie die erzielten und noch nicht erzielten Komponenten und subtrahieren dann die Gebühren einmal. Im Kontrollrechnung: −0,76 + 0 − 0,20 ergibt −0,96. Vergleichen Sie dies mit den [Statistiken](../../../../user_interface/components/statistics.md) zum gleichen Zeitpunkt.

![Realisierter Gewinn, offener Gewinn und Provision im Diagramm](../../../../../../images/designer-pnl-components.png)

## Empfohlene Inhalte

[Vorheriger Wert](prev_value.md)
