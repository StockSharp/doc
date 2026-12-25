# Import

[Hydra](../hydra.md) ermöglicht den Import eigener Daten, die im .csv-Format gespeichert sind. Öffnen Sie für den Import das Menü **Importieren** und wählen Sie den Typ der Börsendaten aus, die Sie importieren möchten.

![Import Bildschirmfoto](../../images/hydra-import-menu.png)

Die folgenden Typen können importiert werden:

- [Kerzen](importing/candles.md)
- [Instrumente](importing/instruments.md)
- [Trades](importing/ticks.md)
- [Orderbücher](importing/order_books.md)
- [Orderprotokoll](importing/order_log.md)
- [Level 1](importing/level_1.md)
- [Nachrichten](importing/news.md)
- [Eigene Transaktionen](importing/transactions.md)

**Sehen Sie sich das [Video-Tutorial](videos/import_task.md) an**

## Was zu überprüfen bevor die Importierung erfolgt

Öffnen Sie die Quelldatei als Text. Wenn eine Zeile vier Feldtrennzeichen enthält, erwarten Sie fünf Spalten. Im Tutorial-Datei werden die Felder durch einen Semikolon getrennt, und die Bruchteile einer Zahl werden durch einen Punkt getrennt. Dies sind unterschiedliche Einstellungen.

![Trennzeichen, übersprungene Kopfzeile und erste zwei Instrumentfelder](../../images/hydra-csv-map.png)

Für eine Datei mit einem Header und zwei Aufzeichnungen wird die erste Zeile übersprungen. Die Felder nach Dateiordnung abgleichen und auf **Vorschau** klicken. Die Tabelle sollte zwei Zeilen enthalten. Falls drei Zeilen vorhanden sind, prüfen Sie, ob die Header im Referenzdatensatz enthalten sind. Das Fehlen von Parsingsfehlern garantiert nicht eine korrekte Feldzuordnung.
