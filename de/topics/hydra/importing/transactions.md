# Transaktionen

Um Ihre eigenen Transaktionen zu importieren, wählen Sie im Hauptmenü der Anwendung **Importieren \=\> Eigene Transaktionen**.

![Transaktionen Bildschirmfoto](../../../images/hydra-import-executions.png)

## Prozess zum Importieren eigener Transaktionen

1. Führen Sie **CSV-Importeinstellungen** aus.

   Siehe Import von [Kerzen](candles.md).
2. Importparameter für [S#](../../api.md)-Felder konfigurieren.

   Siehe Import von [Kerzen](candles.md).
3. Um eine Vorschau der Daten anzuzeigen, klicken Sie auf die Schaltfläche **Vorschau**
4. Klicken Sie auf die Schaltfläche **Importieren**.

## Eine Order mit ihrer Ausführung abgleichen

Machen Sie den Preis und die Menge einer Order getrennt vom Preis und der Menge eines Handels. Im Beispiel entsprechen drei Linien einer Ordnernummer. Eine Handelsausführung erscheint nur in der zweiten Linie. Wenn der Rest abgeschlossen ist, ändert sich die Transaktionsnummer. Um zu bestimmen, wie viel gekauft wurde, summieren Sie die Mengen der Ausführungen mit unterschiedlichen Transaktionsnummern.

![Orderaufgabe, Teilausführung und Stornierung der Restmenge](../../../images/hydra-import-execution.png)

Um [Position](../working_with_data/view_and_export/positions.md) zu überprüfen, wählen Sie das gleiche Portfolio, das Instrument und den gleiche Datum. Ein leerer aktueller Wert bedeutet, dass er in dieser Zeile nicht übermittelt wurde. Ein explizites Nullwert bedeutet, dass die Position auf null wurde.
