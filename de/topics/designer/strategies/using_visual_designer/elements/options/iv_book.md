# IV-Orderbuch

![Designer Implizite Volatilität im Orderbuch 00](../../../../../../images/designer-order-book-implied-volatility-00.png)

Der Würfel wird verwendet, um ein Orderbuch der impliziten Volatilität zu berechnen.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).
- **Orderbuch** - das Orderbuch.

### Ausgehende Anschlüsse

- **Orderbuch** - die Werte des Orderbuchs der impliziten Volatilität.

## Wenn ein Teil der Levels fehlt

Sie benötigen das Orderbuch der Option selbst, das Modell und den aktuellen Preis des zugrundeliegenden Vermögenswerts. Stellen Sie sicher, dass der letzte Handel des zugrundeliegenden Vermögenswerts eingetroffen ist, dass der Preis auf dem ausgewählten Niveau akzeptabel ist und dass das Ablaufdatum noch nicht abgelaufen ist. Das Fehlen eines Ergebnisses für einen bestimmten Preis bedeutet nicht, dass die Volatilität null ist.

Vergleichen Sie die Werte vor der Rundung. Zum Beispiel unterscheiden sich 28,65486 % und 28,65511 % um weniger als 0,01 Prozentpunkt, obwohl sie auf dem Bildschirm als 28,65 und 28,66 erscheinen.

![Optionskurse in implizite Volatilität umrechnen](../../../../../../images/designer-option-depth-input.png)

## Empfohlene Inhalte

[Optionsdesk](option_desk.md)
