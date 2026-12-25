# Marktdatenspeicher

Terminal verwendet den Marktdatenspeicher für Instrumente, Kerzen, Tick-Trades und Orderbücher. Die gemeinsame Designer-Anleitung erklärt die Instrumentenauswahl sowie das Anzeigen und Herunterladen der Historie.

Siehe

[Marktdatenspeicher](../designer/market_data_storage.md)

## Prüfung eines anderen Ordners oder Formats

Passieren Sie die ursprünglichen Einstellungen für Paar, Festplatte und Speicherformat. Wählen Sie ein Instrument aus einem Handelsplatz, einen Tag und eine Datentyp. Für Kerzen müssen Sie zudem das Intervall überprüfen.

Lassen Sie das Speicherlaufwerk unverändert und wechseln Sie nur das Datenformat. Stellen Sie das ursprüngliche Format wieder ein und wählen Sie ein anderes Laufwerk. Eine leere Tabelle kann bedeuten, dass dort keine Daten dieses Typs vorliegen. Beim Wechsel des Formats werden keine Daten verschoben.

Vergleichen Sie den Gesamtumfang zweier Zeitreihen anhand der Offenpreise, Schlusspreise und Volumen. Im Kontrollbeispiel wurden 60-Minuten-Kerzen abgeglichen, während der Rest des Tages nur im ersten Katalog vorhanden war. Setzen Sie die ursprünglichen Einstellungen zurück und überprüfen Sie die Zeitrahmen.
