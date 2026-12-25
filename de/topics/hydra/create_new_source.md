# Neue Quelle erstellen

Um eine eigene Quelle hinzuzufügen, müssen Sie einen eigenen [IMessageAdapter](xref:StockSharp.Messages.IMessageAdapter) erstellen. Wie das geht, ist unter [Erstellen eines eigenen Connectors](../api/connectors/creating_own_connector.md) beschrieben. Nach der Erstellung müssen Sie die resultierende dll-Datei in den Ordner mit [Hydra](../hydra.md) kopieren.

## Ihren Datenstrom testen

Zum ersten Prüfstep genügt es, einen Adapter zu verwenden, der vorbereitete Kerzen für einen Tag aus einer lokalen Datei liest. Beschreiben Sie das Instrument, den Handelsplatz, den Preis- und das Volumenintervall. Bei der Suche werden Instrumente mit dem ursprünglichen Anfrager-Identifier zurückgegeben und die Suche wird auch dann abgeschlossen, wenn das Ergebnis leer ist.

Die Abonnementverarbeitung für den ausgewählten Zeitraum durchführen. Zeilen nach Öffnungszeit in UTC lesen und die Anforderungsrandbedingungen beachten. Zur Überprüfung eine Paarung und einen Tag in der Aufgabe auswählen.

![Demo-CSV-Quelle mit einer Kerzenreihe und Datumsgrenzen](../../images/hydra-local-feed.png)

Stoppen Sie die Aufgabe und öffnen Sie das Ergebnis im [Kerzenfenster](working_with_data/view_and_export/candles.md). Vergleichen Sie die Zeitstempel des ersten und letzten Eintrags, die Schlusskurse und die Volumina mit der Quelldatei. Wiederholen Sie die Prüfung für ein Datum, zu dem die Datei keine Einträge enthält.
