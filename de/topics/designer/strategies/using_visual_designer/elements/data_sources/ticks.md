# Ticks

![Designer Ticks-Datenquelle](../../../../../../images/designer-ticks-00.png)

Dieser Block wird verwendet, um **Tick**-Daten für ein Instrument zu empfangen.

### Eingehende Anschlüsse

- **Instrument** – Instrument, für das Ticks empfangen werden müssen.

### Ausgehende Anschlüsse

- **Tick** – eine Tick-Transaktion.

### Parameter

- **Bei Signal abonnieren** – Daten erst nach Eintreffen eines Auslösers abonnieren.

## Maximaler Volumenanteil innerhalb einer Minute

Verbinden Sie den Tick-Stream mit einem Element, das das maximale Volumen der aktuellen Minute speichert. Wenn die Minute wechselt, wird der Zähler von null ausgehend neu gestartet. Im Tutorialbeispiel treten zwei Handelsvolumina von 105 auf. Wenn nur strikt größere Volumina ausgewählt werden, bleibt nur der Preis des ersten Handels erhalten. Wenn Gleichheit erlaubt ist, wird der zweite Ereignis den Preis ersetzen. Weitere Details finden Sie in [Strategiebeispiel](../../../../videos/strategy_max_volume.md).

![Preis des ausgewählten Ticks am Ausgang des eigenen Blocks](../../../../../../images/designer-largest-tick.png)

## Siehe auch

[Index](index.md)
