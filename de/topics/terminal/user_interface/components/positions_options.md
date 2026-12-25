# Positionen (Optionen)

**Positionen (Optionen)** ist eine grafische Darstellung der Optionsposition: wie ihre Kennzahl vom Preis des Basiswerts abhängt.

Die Optionen werden mit demselben Filter ausgewählt wie im [Optionsdesk](option_desk.md): Basiswert, Ablaufdatum, Strike-Bereich und die Optionen selbst. Die „Was wäre, wenn“-Berechnung unter dem Filter zeigt die Position bei einem anderen Preis des Basiswerts und zu einem anderen Datum.

In der Liste **Wert** wird ausgewählt, was dargestellt wird: **P&L**, **Delta**, **Gamma**, **Theta**, **Vega** oder **Rho**. Unter dem Chart befindet sich eine Tabelle der Werte nach Preisen des Basiswerts: **Preis**, der P&L jetzt, der P&L zum **Ablauf** und die Griechen.

![Terminal Positionsgrafikoptionen 00](../../../../images/terminal-graph-options-positions-00.png)

## Szenario-Prüfung mit zwei Optionen

Das Beispiel modelliert einen langen Call und einen langen Put mit dem gleichen Verfallstermin und einem Ausübungspreis von 47 000. Das Diagramm zeigt den aktuellen Wert und den Ertragswert zum Verfall. Änderungen des Szenarios führen zu keiner Ausführung von Aufträgen.

![Aktueller Wert und Auszahlung bei Verfall einer Position aus zwei Optionen](../../../../images/terminal-option-two-legs.png)

Bei der Zeile 47 000 ist der Ertrag zum Ablauf null, während der Wert vor dem Ablauf positiv sein kann. Bei einem Unterliegendenpreis von 47 094 zahlt der Call 94 pro Einheit. Bei 46 906 zahlt der Put denselben Betrag. Diese Beträge beinhalten keine Prämien und Gebühren.

Verschieben Sie den Einzahlungsdatum, während Sie die Vertragsdauer unverändert lassen. Öffnen Sie dann die Optionenauswahl, entfernen Sie die Put-Option aus der rechten Liste und bestätigen Sie die Änderung. Am Auslaufzeitpunkt bleibt nur die rechte Seite des Payoff-Diagramms erhalten. Um zum ursprünglichen Szenario zurückzukehren, fügen Sie die Put-Option wieder hinzu und stellen Sie das Datum zurück.

## Empfohlene Inhalte

[Optionsdesk](option_desk.md)
