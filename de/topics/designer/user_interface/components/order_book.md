# Orderbuch

Die Komponente **Orderbuch** ist eine Tabelle mit Limit-Orders für Kauf und Verkauf. Oben in der Komponente wählen Sie die Datenquelle aus, aus der die Daten empfangen werden. Die Datenquelle ist der Würfel [Orderbuch-Panel](../../strategies/using_visual_designer/elements/market_depths/order_book_panel.md).

In der Strategie können Sie mehrere unterschiedliche Typen von Orderbüchern (oder Orderbücher aus verschiedenen Instrumenten) gleichzeitig verwenden und sie in verschiedenen Panels anzeigen.

![Designer Markttiefe-Panel](../../../../images/designer-panel-market-depth.png)

Die Abbildung zeigt die Quelle `Raw book` während eines Tests mit historischen BTCUSDT-Daten. Für dieselbe Strategie stehen im Auswahlfeld auch das gruppierte Orderbuch und das Orderbuch mit ergänzten Preisstufen zur Verfügung.

## Wie man das Orderbuch mit einem Handel abgleicht

Zunächst prüfen Sie den Code und den Handelsplatz. Um eine Buy-Order auszuführen, suchen Sie die beste Verkaufsorder vor dem Handel und den ersten Schnappschuss danach. Stellen Sie die Zeiten in Millisekunden miteinander ab. Der Schnappschuss zeigt die verbleibenden Orders auf jeder Ebene an. Das Volumen der ausgeführten Handel kann in [dem Feed](tick_trades.md) gefunden werden, und Ihre eigene Ausführung kann in [den Strategie-Transaktionen](trades.md) überprüft werden.

## Empfohlene Inhalte

[Positionen](positions.md)
