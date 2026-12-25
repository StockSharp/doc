# Strategien außerhalb von Designer ausführen

Zunächst speichern Sie das [Diagramm](../export_import/export.md) und notieren Sie separat die Emulator-Einstellungen. Die Datei beschreibt die Strategie, doch die empfangende Anwendung benötigt weiterhin das Instrument, die Historie und die Berechnungseinstellungen.

## Anmeldung in Shell

1. In [Shell](../../shell.md) öffnen Sie **Emulation**, klicken Sie auf **+** und gehen Sie zur **Vorlagen**-Registerkarte.
2. Wählen Sie **Importieren** aus, geben Sie `Sma.json` an und fügen Sie eine Instanz aus der Liste hinzu. Wenn das Template bereits registriert ist, verwenden Sie die bestehende Einträge.
3. Prüfen Sie die Perioden 10 und 80, das Volumen 1 und die m5-Kerzen. Wählen Sie `BTCUSDT@BNBFT` und den Zeitraum vom 1. März bis zum Beginn des 4. März 2024 in UTC.
4. Starten Sie die Emulation. Im Referenzlauf betrug die Tickgröße 0,01 und die Provision je Ausführung 0,01. Bei 19 Ausführungen fielen 0,19 Provision an. Das Ergebnis sank von 377,32 vor Provision auf 377,13 nach Provision. Die Position betrug +1. Stellen Sie zum Vergleich im Designer dieselben Bedingungen ein.

![Strategievorlagen in Shell vor dem Import](../../../images/designer-shell-import.png)

## Andere Optionen

Der Befehl „Runner“ über [Runner](../../runner.md) erfordert eine Installation. Weitere Details finden Sie unter [Export aus dem Designer](../../runner/export_from_designer.md). Für eine benutzerdefinierte Anwendung mit der [API](../../api.md) konfigurieren Sie die Strategie-Loader, die Datenabfrage und die Laufverwaltung direkt in Ihrer Anwendung.
