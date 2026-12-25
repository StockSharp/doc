# Erste Schritte

Als Beispiel wird die SMA-Strategie betrachtet.

Um den Test auf historischen Daten auszuführen, wählen Sie eine Strategie aus, deren Schema auf der Historie getestet werden soll. Die Strategie wird im Panel [Schemata](../user_interface/schemas.md) im Strategieordner durch Doppelklick auf die gewünschte Strategie ausgewählt.

Laden Sie vor dem Testen Marktdaten (Instrumente, Kerzen, Tick-Trades und/oder Orderbücher). Dies wird im Abschnitt [Marktdatenspeicher](../market_data_storage.md) beschrieben.

Beim Wechsel in den Tab mit der Strategie wird im **Menüband** automatisch der Tab **Backtest** geöffnet. Legen Sie in diesem Tab den Testzeitraum fest (**Von** und **Bis**), wählen Sie im Feld **Instrument** das Instrument und in den Feldern **Speicher** und **Format** den Marktdatenspeicher ([Marktdatenspeicher](../market_data_storage.md)) und das Format, in dem er geschrieben ist.

Im Beispiel mit der SMA-Strategie werden die folgenden Parameter verwendet:

1. Instrument BTCUSDT@BNBFT
2. Zeitraum vom 01.03.2024 bis zum 31.03.2024
3. Ein Speicher, in den die Kerzen dieses Instruments für diesen Zeitraum geladen wurden
4. Speicherformat - **Binär**

Die Strategie selbst bildet auf Fünf-Minuten-Kerzen zwei gleitende Durchschnitte — **SMA 10** und **SMA 80** — und handelt mit dem Volumen, das der Würfel **Vol = 1** im Schema vorgibt.

![Designer Rücktestbeispiel 00](../../../images/designer-example-of-backtesting-00.png)

Nachdem alle erforderlichen Parameter eingerichtet wurden, starten Sie den Strategietest durch Klicken auf die Schaltfläche ![Designer Rücktest-Oberfläche 01](../../../images/designer-interface-backtesting-01.png).

Während oder nach dem Test können Sie Charts und Tabellen mit Testinformationen anzeigen.

![Designer Rücktestbeispiel 02](../../../images/designer-example-of-backtesting-02.png)

Das Diagramm zeigt, dass die Ausführungen wie von der Strategie vorgesehen an den Schnittpunkten der gleitenden Durchschnitte stattfinden.

![Designer Rücktestbeispiel 03](../../../images/designer-example-of-backtesting-03.png)

Im **Positionsdiagramm** ist zu sehen, dass die Position der Strategie zwischen 0 und 1 wechselt: Die Strategie kauft, wenn der kurze Durchschnitt den langen von unten nach oben kreuzt, und schließt die Position bei der umgekehrten Kreuzung.

![Designer Rücktestbeispiel 04](../../../images/designer-example-of-backtesting-04.png)

Das Diagramm **P&L** zeigt, wie sich Gewinn und Verlust der Strategie während des Tests verändert haben, und außerdem die Provision.

## Wie zwei Laufzeiten miteinander vergleichen

Passen Sie den Zeitraum, die Serie, das Instrument und das Anfangsvolumen an. Notieren Sie die Zeit und den Preis des ersten Ausführungsereignisses, die Anzahl der Transaktionen sowie die Position am Ende des Rücktests. Ändern Sie nur den Zeitraum des kurzen gleitenden Durchschnitts. Warten Sie auf die Abschluss des zweiten Rücktests und vergleichen Sie die gleichen Metriken.

Auf dem Diagramm finden Sie zuerst die Kerze, in der sich die Linien in ihrer relativen Position verändert haben. Danach suchen Sie in der Tabelle mit den Handelsvorgängen den ersten Ausführungsbetrag nach dem Signal. Aufgrund eines einzigen Schnittpunkts lässt sich weder der tatsächliche Eintrittspreis noch das Ergebnis des zweiten Laufs bestimmen.

## Zwei Perioden von gleitenden Mittelwerten vergleichen

Führen Sie den **Sma** auf minutengenaue Daten `SBER@MICEX` für den 2. Dezember 2021 mit den Perioden 10 und 80 aus. Für die fünfminütige Quelle aktivieren Sie die Kästchen **Nur gebildet** und **Kleinerer Zeitrahmen**. Notieren Sie die Zeit des Crossovers, den Ausführungspreis und die verbleibende Position.

Ändern Sie nur 10 auf 5. Im Tutorial enden beide Rücktests mit einer Position von +1. Mit einem Volumen von 1 und null Gebühren betragen die Ergebnisse 1,63 und 1,24 jeweils. Um dies zu überprüfen, geben Sie den Zeitraum auf 10 zurück und führen Sie den Test erneut aus. Bei [Exportieren](../export_import/export.md) speichern Sie auch die Simulationsbedingungen, wenn Sie die Ergebnisse in einer anderen Anwendung wiederherstellen möchten.

![Kreuzung zweier gleitender Durchschnitte im gewählten Zeitraum](../../../images/designer-sma-comparison.png)

## Empfohlene Inhalte

[Live-Ausführung](../live_execution/getting_started.md)
