# Index

![Designer Indexansicht 00](../../../../../../images/designer-index-00.png)

Der Würfel wird verwendet, um einen eigenen Index zu erstellen.

### Ausgehende Anschlüsse

- **Handelsinstrument** - der berechnete Index, dargestellt als **Handelsinstrument**.

### Parameter

- **Index** - die mathematische Formel einer Kombination mehrerer Instrumente (zum Beispiel (AAPL@NASDAQ+10)\*(abs(20\/GOOG@NYSE)).
- **Fehler ignorieren** - das gesetzte Flag gibt an, dass Fehler bei der Berechnung des Index ignoriert werden.
- **Erweiterte Informationen berechnen** - das gesetzte Flag gibt an, dass bei der Berechnung des Index zusätzlich zu den Basisinformationen (Gesamtvolumen, Eröffnungspreis, Schlusskurs, Höchstpreis, Tiefstpreis) auch die erweiterten Informationen (Gesamtumsatz, Eröffnungsvolumen, Schlussvolumen, Höchstvolumen, Tiefstvolumen) berechnet werden.

Verfügbare mathematische Formeln entsprechen denen im Würfel [Formel](../common/formula.md).

## Zwei Preise und ein Index

Für `SBER@MICEX` und `GAZP@TQBR` nehmen Sie fünf Minuten Kerzen aus dem gleichen Zeitraum. Subtrahieren Sie das doppelte des Schlusspreises von GAZP vom Schlusspreis von SBER. Prüfen Sie die ersten beiden Punkte manuell. Die Indexberechnung selbst sendet keine Orders.

Um zwei Positionen im Simulator zu [verifizieren](../../../../videos/pair_trading.md), verwenden Sie synchronisierte Kurse. Wenn eine Quelle später aktualisiert wird, prüfen Sie, ob beide Preise innerhalb des gleichen [Synchronisationsfensters](../common/sync.md) liegen.

![Zwei synchronisierte Quellen und die Zweige einer Paarstrategie](../../../../../../images/designer-pair-index.png)

## Empfohlene Inhalte

[Variable](variable.md)
