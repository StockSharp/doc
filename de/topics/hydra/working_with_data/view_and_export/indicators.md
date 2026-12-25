# Indikatoren

Wählen Sie im erscheinenden Panel das Instrument und den gewünschten Zeitbereich aus, geben Sie den Datentyp an, aus dem der Indikator erstellt werden soll, setzen Sie den [Indikator](../../../api/indicators/list_of_indicators.md) und seine Parameter, und klicken Sie dann auf die Schaltfläche ![Hydra Suchschaltfläche](../../../../images/hydra-find.png):

![Hydra Indikator exportieren](../../../../images/hydra-export-indicator.png)

Um den Chart der Werte anzuzeigen, klicken Sie einfach auf die Schaltfläche ![Hydra Kerzen](../../../../images/hydra-candles.png).

![Hydra Indikatoransicht exportieren](../../../../images/hydra-export-indicator-view.png)

Die empfangenen Werte können [in das erforderliche Format exportiert](../export_data.md) werden.

## Prüfung der Berechnung

Für eine SMA mit einer Periode von 3 summieren Sie die ersten drei Schlusskurse und teilen das Ergebnis durch 3. Für den zweiten vollständigen Wert wird der erste Schlusskurs ausgeschlossen und der vierte hinzugefügt. Die Punkte werden nach der Kerzenzeit abgeglichen. Wenn sich der Zeitraum von fünf auf fünfzehn Minuten ändert, deckt die gleiche Periode von 3 nun 45 Minuten anstatt 15 Minuten ab.

![SMA-Einstellungen und Werte nach Uhrzeit](../../../../images/hydra-indicator-values.png)
