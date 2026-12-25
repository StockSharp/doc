# Orderbuch-Panel

![Designer Orderbuch-Panel](../../../../../../images/designer-order-book-panel.png)

Der Würfel dient dazu, das Orderbuch in der spezialisierten grafischen Komponente [Orderbuch](../../../../user_interface/components/order_book.md) anzuzeigen.

Die Komponente [Orderbuch](../../../../user_interface/components/order_book.md) muss aus der Gruppe [Komponenten](../../../../user_interface/components.md) der Registerkarten **Backtest** oder **Handel** hinzugefügt werden. Weitere Informationen zur Komponente [Orderbuch](../../../../user_interface/components/order_book.md) finden Sie im Abschnitt [Orderbuch](../../../../user_interface/components/order_book.md).

### Eingehende Anschlüsse

- **Orderbuch** - das Orderbuch, das angezeigt werden soll.
- **Auftrag** - eine Order, deren Volumen in der Spalte *Eigenes Volumen* angezeigt werden soll.
- **Auftragsfehler** - ein Fehler bei der Registrierung oder Stornierung einer Order, für den eine Animation angezeigt werden soll.

## Warum ist die Tabelle leer?

Prüfen Sie nacheinander das Ausgabe-[Orderbuch](order_book.md), die Verbindung zum Panel und die ausgewählte Quelle des grafischen Elements. Falls mehrere Strategien offen sind, stellen Sie sicher, dass die Tabelle dem richtigen Dokument zugeordnet ist. Nach Abschluss der Prüfung wechseln Sie auf die benachbarte Registerkarte und zurück. Der letzte erhaltene Screenshot sollte weiterhin sichtbar sein.

## Siehe auch

[Gruppiertes Orderbuch](grouped_order_book.md)
