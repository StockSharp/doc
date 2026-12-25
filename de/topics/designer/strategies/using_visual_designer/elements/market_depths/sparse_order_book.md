# Ausgedünntes Orderbuch

![Designer Ausgedünntes Orderbuch 01](../../../../../../images/designer-sparse-order-book-01.png)

![Designer Ausgedünntes Orderbuch 00](../../../../../../images/designer-sparse-order-book-00.png)

Der Würfel ergänzt fehlende Preisstufen auf beiden Seiten des Orderbuchs und zwischen dem besten Kauf- und Verkaufskurs. Die eingefügten Stufen haben das Volumen null. Bei einer Schrittweite von 1 zeigt die Abbildung zusätzliche Stufen bei 98 und 101.

### Eingehende Anschlüsse

- Orderbuch – das ursprüngliche Orderbuch.

### Ausgehende Anschlüsse

- Orderbuch – das Orderbuch mit ergänzten Preisstufen.

### Parameter

- **Preisbereich** – die Schrittweite zwischen den eingefügten Stufen, angegeben in Preiseinheiten.

## Unterscheiden Sie einen leeren Preisebene von einer Order

Vergleichen Sie den gleichen Schnappschuss in Abständen von 0,01 und 0,02. Die hinzugefügten Zeilen weisen einen Volumenwert von null auf. Um die tatsächlichen besten Preise in einer solchen Tabelle zu ermitteln, suchen Sie den ersten nicht-null Volumenwert auf jeder Seite. Für die Berechnung des Spreads basierend auf ursprünglichen Orders verwenden Sie das Orderbuch vor der Eintragung leerer Levels.

![Schrittweite für fehlende Preisstufen](../../../../../../images/designer-sparse-depth.png)

## Empfohlene Inhalte

[IV-Orderbuch](../options/iv_book.md)

[Gekürztes Orderbuch](truncated_order_book.md)
