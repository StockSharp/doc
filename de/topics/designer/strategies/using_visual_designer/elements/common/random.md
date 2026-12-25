# Zufallswert

![Designer Zufall 00](../../../../../../images/designer-random-00.png)

Dieser Block wird verwendet, um einen Zufallswert zu generieren.

## Eingehende Anschlüsse

- **Auslöser** - das Signal (jeder Wert außer `False`), das den Zeitpunkt bestimmt, zu dem ein generierter Zufallswert über den ausgehenden Anschluss weitergegeben werden soll.

## Ausgehende Anschlüsse

- **Wert** - ein Zufallswert.

## Parameter

- **Min** - die minimal zulässige Wertgrenze.
- **Max** - die maximal zulässige Wertgrenze.

![Designer Zufall 01](../../../../../../images/designer-random-01.png)

## Testen Sie beide Zweige mit deterministischen Eingaben

Verbinden Sie die Ausgabe mit dem Vergleich `> 2`. Stellen Sie beide Grenzen auf 2 ein. Überprüfen Sie das falsche Ergebnis. Danach stellen Sie den Bereich von 3 bis 4 ein, um den true-Branch zu überprüfen. Nur danach erweitern Sie den Bereich auf beiden Seiten der Schwelle. Die Ergebnisse einzelner Laufzeiten können abweichen. Für die Prüfung der Rentabilität verwenden Sie reproduzierbare Eingabedaten.

![Unter- und Obergrenze des Zufallszahlengenerators](../../../../../../images/designer-random-bounds.png)

## Siehe auch

[P&L-Strategie](pnl_strategy.md)
