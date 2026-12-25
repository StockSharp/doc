# Instrumentenzuordnung

Siehe den Abschnitt [Instrumente-Verbindungen zuordnen](../instruments_and_boards/matching_instruments_connections.md).

## Dem Kunden einen anderen Handelsplatzcode senden

Im Panel **Instrumente und Verbindungen** wählen Sie **Hydra als Server** aus. Die ersten beiden Spalten definieren den Code und den Handelsplatz für den Kunden. Die beiden Spalten rechts spezifizieren das Instrument und den Handelsplatz im Adapter. Auch wenn der Instrumentcode gleich ist, füllen Sie beide Feldpaare aus.

![Zuordnung von BTCUSDT@DEMO beim Client zu BTCUSDT@BNB im Adapter](../../../images/hydra-server-symbol-map.png)

Die Referenzdaten aus dem Kundenantrag erhalten, dann die Daten für einen bekannten Tag mit dem Code `BTCUSDT@DEMO`. Die Kerzen werden mit der ursprünglichen Serie `BTCUSDT@BNB` verglichen. Zur Kontrolle wird ein Instrument angefordert, das nicht in der Tabelle enthalten ist. Der Handelsplatz sollte unverändert bleiben.
