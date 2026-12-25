# Kerzen

Hydra kann Kerzen aus heruntergeladenen Trades erzeugen und die Ergebnisse exportieren. Die Anleitung zur Kerzenerzeugung erklärt die Auswahl des Kerzentyps und seiner Parameter.

Siehe Abschnitt [Kerzenerzeugung](../candles_generation.md).

## Wie ein gespeichertes Tag zu lesen

Öffnen Sie **Marktdaten → Kerzen**. Wählen Sie `BTCUSDT@BNB` und einen Tag aus, an dem die Quelle Daten gespeichert hat. Legen Sie den Intervall auf 5 Minuten fest, wählen Sie **Aufbauen aus → Nicht bauen** aus und klicken Sie auf **Suchen**. Wenn das Intervall weiterhin auf 1 Minute bleibt und der Speicher nur fünfminütige Kerzen enthält, sehen Sie **Keine Daten verfügbar**.

![Startzeit, Kurse, Volumen und Status der Fünfminutenkerzen](../../../../images/hydra-five-minute-bars.png)

Für den Handel ohne Unterbrechung enthält ein Tag von 00:00 bis 23:55 UTC 288 fünfminütige Intervalle. In Moskauer Zeit entspricht dies 03:00 bis 02:55 des nächsten Tages. Der Datumswechsel am Ende der Tabelle ist aufgrund der Zeitzone verursacht.

## Ein fünfzehn-minütiges Intervall überprüfen

Nehmen Sie die drei abgeschlossenen Kerzen ab 03:00, 03:05 und 03:10. Verwenden Sie den Eröffnungskurs der ersten und den Schlusskurs der dritten, den höchsten Höchstkurs und den niedrigsten Tiefstkurs. Addieren Sie die drei Volumina. Vergleichen Sie die fünf Werte mit der Viertelstundenkerze ab 03:00. Am Referenztag stimmten alle 96 Intervalle überein.
