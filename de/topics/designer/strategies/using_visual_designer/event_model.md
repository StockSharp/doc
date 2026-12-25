# Ereignismodell

Der Ansatz zum Erstellen von Schemas im [Designer](../../../designer.md) basiert auf der Erzeugung und anschließenden Verarbeitung von Ereignissen. Beim Erstellen einer Strategie ist nicht bekannt, wann ein Ereignis zur Änderung von Marktdaten eintritt, aber Sie können dieses Ereignis abonnieren und entsprechend verarbeiten.

Jeder Würfel im [Designer](../../../designer.md), der einen Ausgabeparameter hat, ist ein Ereigniserzeuger. Würfel mit einem Eingabeparameter können das Ereignis abonnieren, das vom ausgehenden Parameter erzeugt wird. Ein Ereignis zu abonnieren bedeutet nichts anderes, als eine Verbindungslinie zwischen zwei Würfeln zu erstellen.

Im Beispiel übergibt der Würfel [Orderbuch](elements/market_depths/order_book.md) jede Aktualisierung an den verbundenen [Konverter](elements/converters/converter.md). Der Konverter liest `Bids[4].Price` und gibt den fünften Geldkurs an die verbundenen Würfel weiter.

![Designer Ereignismodell 00](../../../../images/designer-event-model-00.png)

## Zwei Ereignisse innerhalb einer Kerze

Verbinden **Kerzen** mit SMA 3 und SMA 7. Sobald beide Durchschnitte bereit sind, kann eine Kerze-Update-Aktion das [Verknüpfung](elements/common/combination.md)-Block zweimal auslösen. Legen Sie einen Breakpoint auf dessen Ausgabe fest. Bei jeder Pause notieren Sie die Uhrzeit der Quellkerze und den resultierenden Wert. Zwei Aufrufe mit derselben Uhrzeit bedeuten nicht, dass zwei Kerzen eingetroffen sind.

![Zwei Durchschnittszweige mit gemeinsamem Ausgang](../../../../images/designer-branch-events.png)

## Empfohlene Inhalte

[Erste Strategie](first_strategy.md)
