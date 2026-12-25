# Besten Preis für ein Instrument abrufen

Diese Schaltung liest den besten Geldkurs des gewählten Instruments.

![Designer Beste Kurse für das Tool abrufen 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

Der Würfel [Orderbuch](../elements/market_depths/order_book.md) empfängt Aktualisierungen für das in der Strategie gewählte Instrument, wenn sein Instrumenteneingang frei bleibt. Verbinden Sie seinen Orderbuchausgang mit einem [Konverter](../elements/converters/converter.md).

Setzen Sie den Typ des Konverters auf **Orderbuch**. Öffnen Sie **Eigenschaft**, geben Sie `BestBid.Price` ein und klicken Sie auf **Anwenden**. Jede Aktualisierung mit einem Kaufangebot liefert den besten Geldkurs.

## Unvollständiges Paar und Timeout

Spielen Sie eine Aufzeichnung ab, in der zunächst nur ein Briefkurs vorliegt. Setzen Sie das [Zeitlimit für die Synchronisierung](../elements/common/sync.md) auf eine Sekunde. Im Beispiel kommt das nächste Update nach 23 Sekunden. Es darf das abgelaufene Paar nicht mehr vervollständigen. Die folgenden Kurse 305,26 und 305,22 ergeben einen Spread von 0,04.

## Empfohlene Inhalte

[Aktuelle Position abrufen](get_current_position.md)
