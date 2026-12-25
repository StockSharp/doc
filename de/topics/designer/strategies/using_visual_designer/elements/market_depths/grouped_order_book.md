# Gruppiertes Orderbuch

![Designer Gruppiertes Orderbuch 01](../../../../../../images/designer-grouped-order-book-01.png)

![Designer Gruppiertes Orderbuch 00](../../../../../../images/designer-grouped-order-book-00.png)

Der Würfel fasst Preisstufen auf jeder Seite des Orderbuchs zusammen und addiert ihre Volumina. Im Beispiel beträgt der Preisbereich 3. Die Kaufvolumina 1 bei 100 und 2 bei 99 erscheinen gemeinsam als Volumen 3 bei 100.

### Eingehende Anschlüsse

- **Orderbuch** - das zu gruppierende Orderbuch.

### Ausgehende Anschlüsse

- **Orderbuch** - das gruppierte Orderbuch.

### Parameter

- **Preisbereich** - der Preisbereich, in dem Orders gruppiert werden.

## Prüfen Sie die Summe der Volumina

Setzen Sie den Bereich auf 0,02 und vergleichen Sie den ersten Schnappschuss mit dem ursprünglichen Orderbuch. Summieren Sie die Volumina der ursprünglichen Levels, die in die erste Gruppe eintreten, und überprüfen Sie den Preis an der Grenze der nächsten Gruppe. Wiederholen Sie dies auf der anderen Seite und ändern Sie den Bereich auf 0,03.

Bei einem unveränderten vollständigen Orderbuch bleibt die Summe auf jeder Seite gleich. Am Ende der Referenzaufzeichnung für `SBER@MICEX` sind das 13 031 auf der Kaufseite und 17 386 auf der Verkaufsseite. Vergleichen Sie die Summen vor einer zusätzlichen Begrenzung der Tiefe.

![Aufträge im Orderbuch nach Preis gruppieren](../../../../../../images/designer-grouped-depth.png)

## Empfohlene Inhalte

[Ausgedünntes Orderbuch](sparse_order_book.md)
