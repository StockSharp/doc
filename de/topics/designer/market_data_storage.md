# Marktdatenspeicher

Die gleiche Strategie kann auf [verschiedene Datenspeicher](market_data_storage/getting_started.md) verwiesen werden. Bevor die Ergebnisse verglichen werden, stellen Sie sicher, dass die Ordnerwurzeln unterschiedlich sind und dass das erforderliche Datum und die Datentypen in beiden Kalendern markiert sind. Um Daten von Hydra zu laden, beginnen Sie mit [einem vollständigen Tag](market_data_storage/download_market_data.md).

Der Speicher für historische Daten ist dafür vorgesehen, Marktdaten (Instrumente, Kerzen, Tick-Trades und Orderbücher) aus verschiedenen Quellen zu laden und in einem lokalen oder entfernten Speicher abzulegen. [Designer](../designer.md) kann Quellen sowohl für historische als auch für Echtzeitdaten verwenden ([Konnektoren](../api/connectors.md)). Die gespeicherten Informationen stehen anschließend Handelsstrategien zur Verfügung.

Um den Tab **Marktdaten** zu öffnen, wechseln Sie zum Tab **Allgemein** und klicken auf die Schaltfläche **Marktdaten**. Der Bereich **Marktdaten** ist in drei Bereiche unterteilt. Der linke Bereich enthält die Liste aller empfangenen Instrumente aus allen Quellen, die jemals verbunden waren. Die mittleren Bereiche enthalten die aktiven Instrumente. Mit diesen Instrumenten können Sie die heruntergeladene Historie herunterladen oder anzeigen. Der rechte Bereich zeigt die verfügbaren Daten für das im mittleren Bereich ausgewählte Instrument; außerdem können Sie Daten für das ausgewählte Instrument herunterladen.

![Designer Repository historischer Daten 00](../../images/designer-repository-of-historical-data-00.png)

Wählen Sie unter **Aktiv** ein Instrument. Wählen Sie rechts den Speicher für historische Daten aus oder [legen Sie einen neuen an](market_data_storage/getting_started.md). Anschließend sehen Sie, welche Daten für das Instrument vorliegen.

## Wie man einen Tag für das Testen auswählt

Öffnen Sie die Marktdaten und wählen Sie das Speicherlaufwerk, das Datenformat sowie das Instrument mit seinem Handelsplatz. Suchen Sie zunächst die Reihe im Kalender und prüfen Sie das Datum in dieser Zeile. Eine Tageskerze bedeutet nicht, dass auch Minutenkerzen für diesen Tag vorliegen.

Gehen Sie zu den Rücktest-Einstellungen und geben Sie den Zeitraum separat an. Die Kalenderanzeige zeigt die Verfügbarkeit der Daten, während die Berechnungsrandwerte durch die Strategie festgelegt werden. Beim Neustart stellen Sie sicher, dass der Intervall im **Kerzen**-Block mit dem überprüften Zeitreihenabschnitt übereinstimmt oder eine verfügbare Quelle zur Konstruktion ausgewählt wird.

## Empfohlene Inhalte

[Erste Schritte](market_data_storage/getting_started.md)
