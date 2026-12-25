# Black-Scholes

![Black-Scholes-Optionsmodellblock im Designer](../../../../../../images/designer-black-scholes-00.png)

Dieser Block wird verwendet, um ein Optionspreismodell zu erstellen.

### Eingehende Anschlüsse

- **Option** – ein Vertrag für den welchen ein Modell erstellt wird.

### Ausgehende Anschlüsse

- **Modell** - das Preismodell (zum Beispiel Black-Scholes).

### Parameter

- **Black-Modell** — aktivieren für Black-Modell, deaktivieren für Black-Scholes-Modell.

## Wie ein Modell ausgewählt und die Premiumgebühr überprüft wird

Ein Optionskontrakt an den Eingang **Option** übermitteln. Für das Black-Scholes-Modell deaktivieren Sie das Kontrollkästchen **Black-Modell**. Für das Black-Modell aktivieren Sie das Kontrollkästchen. Den Ausgang **Modell** an das Block [Optionskennzahlen](greeks.md) weiterleiten.

In diesem Beispiel wählen Sie eine Call-Option mit einem Ausübungspreis von 110 000, wählen **Prämie** und setzen die Standardabweichung auf 0,28. Ändern Sie nur den Preis des Grundwertes und vergleichen Sie die Ergebnisse zum gleichen Zeitstempel. Halten Sie den Bewertungsdatum und die Volatilität konstant, während Sie das Modell prüfen.

![Prämienberechnung im Block für Optionskennzahlen](../../../../../../images/designer-option-premium.png)

## Siehe auch

[Absicherung](hedging.md)
