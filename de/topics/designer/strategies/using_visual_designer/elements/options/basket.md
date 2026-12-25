# Basket

![Designer Black-Scholes-Korb 00](../../../../../../images/designer-black-basket-00.png)

Dieser Block wird verwendet, um ein Optionspreismodell zu erstellen.

### Eingehende Anschlüsse

- **Optionen** - die Strikes, für die das Modell erstellt werden soll.

### Ausgehende Anschlüsse

- **Modell** - das Preismodell (zum Beispiel Black-Scholes).

### Parameter

- **Black-Modell** - ein Flag, das angibt, ob ein Black-Scholes-Modell erstellt werden soll.

![Designer Black-Scholes-Korb 01](../../../../../../images/designer-black-basket-01.png)

## Wie man den Gesamtdelta überprüft

Fügen Sie Optionen auf ein einziges zugrundeliegendes Instrument zur Creme hinzu. Für die Prüfung verwenden Sie einen Berechnungspunkt, identische Ausübungspreise und Volatilitäten. Multiplizieren Sie den Delta jedes Vertrags mit seiner Position, berücksichtigen Sie das Vorzeichen, und summieren Sie die Ergebnisse. Berücksichtigen Sie die Position im zugrundeliegenden Instrument, wenn es in der Berechnung enthalten ist.

Ein Zeitstempel kann mehrere Aktualisierungen entsprechen. Überprüfen Sie den endgültigen Zustand nach der Verarbeitung beider Aufträge anhand der **Ausführungen** und **Positionen**-Tabelle.

![Delta eines Optionskorbs berechnen](../../../../../../images/designer-basket-delta.png)

## Siehe auch

[Black-Scholes](black_scholes.md)
