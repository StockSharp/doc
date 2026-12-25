# Absicherung

> [!NOTE]
> Diese Seite beschreibt einen Baustein aus älteren Designer-Versionen. Die aktuelle Palette führt diesen Baustein nicht mehr.

Der Würfel wird zur Absicherung von Optionspositionen verwendet.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).
- **Handelsinstrument** - das Instrument, also der Basiswert.
- **Volumen** - der numerische Wert des Volumens.
- **Position nach Basiswert** - die Position im Basiswert.
- **Markierung** - das Signal (Flag), das den Absicherungsprozess startet.

### Ausgehende Anschlüsse

- **Auftrag** - die registrierte Order, die verwendet werden kann, um über das Element **Trades nach Order** Trades dafür zu erhalten und sie mit dem Würfel **Diagrammbereich** im Chart anzuzeigen.

### Parameter

- **Hedging-Typ** - der Absicherungstyp; mögliche Werte sind Delta, Gamma, Vega, Theta oder Rho.

## Wie ein altes Diagramm überprüfen

Beginnen Sie mit dem [Korb](basket.md) und der Delta-Berechnung im aktuellen Palette. Verwenden Sie einen einzigen Schnappschuss, um die Werte nach jeder Ausführung und nach dem zweiten Handel zu vergleichen. Die Berechnung des Risikos führt allein keine Hedging-Futures-Order aus. Bei der Migration des Diagramms prüfen Sie die Entscheidungslogik, das Volumenlimit und die Ausführungsbestätigung getrennt im lokalen Emulator.

## Empfohlene Inhalte

[Optionsquotierung](options_quoting.md)
