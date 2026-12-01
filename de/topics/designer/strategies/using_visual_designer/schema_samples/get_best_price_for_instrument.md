# Besten Preis für ein Instrument abrufen

Diese Schaltung liest den besten Geldkurs des gewählten Instruments.

![Designer Beste Kurse für das Tool abrufen 00](../../../../../images/designer_get_best_quote_for_instrument_00.png)

Der Würfel [Orderbuch](../elements/market_depths/order_book.md) empfängt Aktualisierungen für das in der Strategie gewählte Instrument, wenn sein Instrumenteneingang frei bleibt. Verbinden Sie seinen Orderbuchausgang mit einem [Konverter](../elements/converters/converter.md).

Setzen Sie den Typ des Konverters auf **Orderbuch**. Öffnen Sie **Eigenschaft**, geben Sie `BestBid.Price` ein und klicken Sie auf **Anwenden**. Jede Aktualisierung mit einem Kaufangebot liefert den besten Geldkurs.

## Empfohlene Inhalte

[Aktuelle Position abrufen](get_current_position.md)

