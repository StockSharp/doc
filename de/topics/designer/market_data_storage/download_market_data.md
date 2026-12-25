# Marktdaten herunterladen

Um historische Daten für ein Instrument zu erhalten, wählen Sie das erforderliche Instrument aus der Liste **Alle Instrumente** und verschieben es in die Liste **Aktive Instrumente**. Legen Sie den Zeitraum der historischen Daten fest, wählen Sie Typ und Zeitrahmen für Kerzen aus und klicken Sie auf die Schaltfläche **Starten**. Alle Daten werden im [Marktdatenspeicher](../market_data_storage.md) gespeichert.

Wenn das Herunterladen abgeschlossen ist, erscheint neben der Schaltfläche **Starten** sein Ergebnis: **Ausgeführt**, **Vorgang abgebrochen** oder **Fehlgeschlagen** mit dem Grund des Fehlers.

![Designer Schnellstart 02](../../../images/designer-quick-start-02.png)

## Ein Tag Daten aus Hydra laden

In Hydra wählen Sie die Quelle **Binance-Historie**, das Instrument `BTCUSDT@BNB` und fünf Minuten Kerzen. Für einen Tag legen Sie den Zeitraum auf den 21. Dezember 2025 in beiden Grenzen des Auftrags fest. Deaktivieren Sie die reale Zeitfortsetzung. Geben Sie einen separaten Ordner, den binären Format, und warten Sie auf das Abschließen der Ladenphase.

Im Designer öffnen Sie **Marktdaten**. Wählen Sie die gleiche Wurzel, Format und Handelsplatz. Am gewünschten Datum prüfen Sie das Feld in der Spalte **m5**. Bevor Sie die Daten mit dem Log vergleichen, konvertieren Sie die Zeiten in eine einzige Zeitzone.

![Instrument und Datentyp in einer Hydra-Aufgabe](../../../images/designer-hydra-history.png)
