# Ereignismodell

Der Ansatz zum Erstellen von Schemas im [Designer](../../../designer.md) basiert auf der Erzeugung und anschließenden Verarbeitung von Ereignissen. Beim Erstellen einer Strategie ist nicht bekannt, wann ein Ereignis zur Änderung von Marktdaten eintritt, aber Sie können dieses Ereignis abonnieren und entsprechend verarbeiten.

Jeder Würfel im [Designer](../../../designer.md), der einen Ausgabeparameter hat, ist ein Ereigniserzeuger. Würfel mit einem Eingabeparameter können das Ereignis abonnieren, das vom ausgehenden Parameter erzeugt wird. Ein Ereignis zu abonnieren bedeutet nichts anderes, als eine Verbindungslinie zwischen zwei Würfeln zu erstellen.

Im Beispiel übergibt der Würfel [Orderbuch](elements/market_depths/order_book.md) jede Aktualisierung an den verbundenen [Konverter](elements/converters/converter.md). Der Konverter liest `Bids[4].Price` und gibt den fünften Geldkurs an die verbundenen Würfel weiter.

![Designer Ereignismodell 00](../../../../images/designer_event_model_00.png)

## Empfohlene Inhalte

[Erste Strategie](first_strategy.md)

