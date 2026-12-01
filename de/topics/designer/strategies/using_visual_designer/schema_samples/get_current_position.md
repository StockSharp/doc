# Aktuelle Position abrufen

Diese Schaltung berechnet die Ordermenge zur Umkehr einer Position.

![Designer Bestimmung der Volumenposition 00](../../../../../images/designer_determination_of_volume_position_00.png)

Der Würfel [Position](../elements/positions/current.md) liest die Position für das in der Strategie gewählte Instrument und Portfolio, wenn beide Eingänge frei bleiben. Verbinden Sie den Ausgang mit dem Eingang `pos` beider **Formel**-Würfel.

Verwenden Sie `pos + 1` mit der **Validierung** `pos == 0`. Bei einer leeren Position ergibt dieser Zweig die Startmenge 1. Mit `abs(pos) * 2` und der **Validierung** `pos != 0` erhalten Sie die Menge zur Umkehr einer offenen Position.

Verbinden Sie beide Formelausgänge mit **Kombination** vom Typ **Numerischer Wert**. Nur der Zweig mit erfüllter Validierung gibt einen Wert aus.

## Empfohlene Inhalte

[Preisniveau im Orderbuch abrufen](get_order_book_price_level.md)

