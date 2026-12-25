# Instrument erstellen

Ein Klick auf die Schaltfläche **Instrument erstellen** ![Designer Schaltfläche Hinzufügen 00](../../../images/designer-creation-tool-00.png) öffnet das Fenster **Bearbeitung**. Um ein Instrument zu erstellen, füllen Sie die Instrumenteigenschaften aus und klicken auf die Schaltfläche **OK**:

![Designer Schaltfläche Hinzufügen 01](../../../images/designer-creation-tool-01.png)

Instrumente aus verschiedenen Quellen haben einheitliche Identifikatoren. Dies dient dazu, dass der Code des Handelsroboters nicht vom Verbindungstyp abhängt ([Konnektoren](../../api/connectors.md)). Für den Instrumentidentifikator wird die folgende Syntax verwendet: **\[Instrumentencode\]@\[Handelsplatzcode\]**. Für Apple-Aktien an der NASDAQ-Börse lautet der Identifikator zum Beispiel **AAPL@NASDAQ**.

Bevor eine Karte erstellt wird, öffnen Sie den Verzeichnisordner für die Historie und überprüfen Sie die vollständige Kennung. Zum Beispiel für Sber-Aktien sind der Code `SBER` sowie der gleiche Handelsplatz wie im lokalen Archiv erforderlich. Der gleiche kurze Code auf verschiedenen Handelsplätzen führt zu unterschiedlichen Instrumenten. Nach dem Speichern finden Sie die Eintragung im Fenster zur Auswahl des Instruments der Strategie. Überprüfen Sie den Code und den Handelsplatz in separaten Spalten.

## Empfohlene Inhalte

[Instrument bearbeiten](edit_instrument.md)
