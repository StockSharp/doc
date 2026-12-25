# Indexer

> [!NOTE]
> Diese Seite beschreibt einen Baustein aus älteren Designer-Versionen. Die aktuelle Palette führt diesen Baustein nicht mehr.

Das Element wird verwendet, um ein Element aus einer Sammlung mit dem angegebenen Index abzurufen.

### Eingehende Anschlüsse

- **Beliebige Daten** – die Sammlung von Elementen.

### Ausgehende Anschlüsse

- **Beliebige Daten** - das Element aus der Sammlung mit dem in den Parametern angegebenen Index.

### Parameter

- **Index** - der Index des erforderlichen Elements.

## Wie man einen Level in einem neuen Diagramm erhält

Um die Marktdurchschnittsebene zu lesen, verwenden Sie den [Konverter](converter.md) mit dem Typ **Orderbuch**. Im Feld **Eigenschaft** geben Sie `Bids[2].Price` ein und klicken Sie auf **Anwenden**. Dies ist der dritte Kaufpreis. Für das Volumen auf derselben Ebene geben Sie `Bids[2].Volume` an. Wenn weniger als drei Ebenen vorhanden sind, tritt kein Ausgabeevent auf. Diese Methode eignet sich für die [Ebeneauswahl](../../schema_samples/get_order_book_price_level.md), ersetzt jedoch keine beliebige Zugriff auf eine Sammlung.

![Dritter Geldkurs aus dem Orderbuch](../../../../../../images/designer-depth-property.png)

## Empfohlene Inhalte

[Konverter](converter.md)
