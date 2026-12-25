# Gekürztes Orderbuch

![Gekürztes Orderbuch Bildschirmfoto](../../../../../../images/designer-marketdepthtruncatediagramelement-00.png)

Der Würfel wird verwendet, um ein auf eine angegebene Tiefe gekürztes Orderbuch zu erhalten.

### Eingehende Anschlüsse

- **Orderbuch** ist ein Orderbuch, das gekürzt werden soll.

### Ausgehende Anschlüsse

- **Orderbuch** ist das gekürzte Orderbuch.

### Parameter

- **Tiefe** - die maximale Tiefe des Orderbuchs.

## Prüfen Sie die Tiefenbegrenzung des Orderbuchs

Lassen Sie drei Levels auf jeder Seite und übergeben Sie das Ergebnis an den [Konverter](../converters/converter.md). Für einen Kaufauftrag geben Sie `Bids[2].Price` an. Im ersten Beispielbild beträgt der Preis 305,21. Die Auswahl von `Bids[4].Price` erzeugt kein Signal, da das fünfte Level ausgeschlossen wurde. Ebenso prüfen Sie `Asks[2].Price` auf der Verkaufsseite.

![Anzahl der Preisstufen im Orderbuch begrenzen](../../../../../../images/designer-depth-limit.png)

## Empfohlene Inhalte

[IV-Orderbuch](../options/iv_book.md)
