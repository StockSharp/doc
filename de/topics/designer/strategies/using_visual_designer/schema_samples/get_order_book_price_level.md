# Preisniveau im Orderbuch abrufen

Diese Schaltung ermittelt den Preis der fünften Geldkursstufe.

![Designer Ereignismodell 00](../../../../../images/designer-event-model-00.png)

Verbinden Sie den Ausgang von [Orderbuch](../elements/market_depths/order_book.md) mit einem [Konverter](../elements/converters/converter.md) vom Typ **Orderbuch**.

Öffnen Sie **Eigenschaft**, geben Sie `Bids[4].Price` ein und klicken Sie auf **Anwenden**. Die Indizes beginnen bei 0. Index 4 wählt den fünften Geldkurs. `Bids[4].Volume` liefert die Menge auf derselben Stufe. Fehlt diese Stufe, gibt der Konverter keinen Wert aus.

## Empfohlene Inhalte

[Strategiegalerie](../../../strategy_gallery.md)

