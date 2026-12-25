# Aktuelle Position abrufen

Diese Schaltung berechnet die Ordermenge zur Umkehr einer Position.

![Designer Bestimmung der Volumenposition 00](../../../../../images/designer-determination-of-volume-position-00.png)

Der Würfel [Position](../elements/positions/current.md) liest die Position für das in der Strategie gewählte Instrument und Portfolio, wenn beide Eingänge frei bleiben. Verbinden Sie den Ausgang mit dem Eingang `pos` beider **Formel**-Würfel.

Verwenden Sie `pos + 1` mit der **Validierung** `pos == 0`. Bei einer leeren Position ergibt dieser Zweig die Startmenge 1. Mit `abs(pos) * 2` und der **Validierung** `pos != 0` erhalten Sie die Menge zur Umkehr einer offenen Position.

Verbinden Sie beide Formelausgänge mit **Kombination** vom Typ **Numerischer Wert**. Nur der Zweig mit erfüllter Validierung gibt einen Wert aus.

## Gefüllte Position und aktive Aufträge

Machen Sie die **Aktuelle Position** mit Ausführungen für das gleiche Instrument und das gleiche Portfolio abgleichbar. Falls die Registrierung verzögert ist oder eine Order teilweise ausgeführt wurde, berechnen Sie separat den verbleibenden ungefüllten Orderbetrag. Eine Nullposition vor dem ersten Handel gewährleistet nicht, dass ein neuer Eintrittsorder erneut ausgestellt werden kann.

## Empfohlene Inhalte

[Preisniveau im Orderbuch abrufen](get_order_book_price_level.md)
