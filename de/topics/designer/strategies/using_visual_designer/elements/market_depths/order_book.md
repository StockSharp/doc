# Orderbuch

![Designer Orderbuch 00](../../../../../../images/designer-order-book-00.png)

Der Würfel wird verwendet, um das Orderbuch für das angegebene Instrument zu erhalten.

### Eingehende Anschlüsse

- **Handelsinstrument** - das Instrument, für das ein Orderbuch abgerufen werden muss.

### Ausgehende Anschlüsse

- **Orderbuch** - Änderungen des Orderbuchs ab dem Zeitpunkt, an dem Sie den Datenempfang abonnieren (Eingang des Instruments am Eingang des Elements).

## Von Quelle zur Tabelle

Prüfen Sie, ob der Speicher Orderbuch-Nachbildungen enthält. Verbinden Sie die Ausgabe mit der Eingabe des [Orderbuchfenster](order_book_panel.md) und fügen Sie das Komponente **Orderbuch** vor dem Start hinzu. Wählen Sie das erstellte Panel als Quelle. Beim Breakpoint, bevor die zweite Nachbildung übertragen wird, kann die Tabelle noch die erste anzeigen. Vergleichen Sie die Daten nach Zeit.

![Orderbuchquelle mit dem Instrument verbunden](../../../../../../images/designer-depth-view.png)

## Empfohlene Inhalte

[Gruppiertes Orderbuch](grouped_order_book.md)
