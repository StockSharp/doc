# Emulation

Für den ersten Rücktest öffnen Sie **Emulation**. Die Shell liest die Historie aus der Festplatte und simuliert Order-Ausführungen. Eine Verbindung zu einem Broker ist nicht erforderlich.

## Parameter des Durchlaufs

1. Klicken Sie auf **+** und wählen Sie die SMA-Strategie. Für Ihre Logik können Sie [den Code-Vorlage öffnen und den Debugger starten](../create_strategy.md).
2. Öffnen Sie das Zahnradsymbol in der Strategiezeile. Im Abschnitt **Einstellungen → Parameter** setzen Sie das Instrument auf `BTCUSDT@BNBFT`, das Portfolio auf `backtest`, den Volumenwert auf 1, Kerzen mit 15-minütigen Intervallen und gleitende Mittelwerte über 30 und 80 Kerzen. Falls nur ein Teil der Liste sichtbar ist, ziehen Sie die Oberkante des Bereichs nach oben.
3. Öffnen Sie die **Historie**-Registerkarte. Wählen Sie den Zeitraum vom 1. März bis zum 31. März 2024. Im Build mit amerikanischem Datumsformat wird der 2. März als `3/2/2024` dargestellt. Überprüfen Sie das Datum mithilfe des Kalenders rechts neben dem Feld.

![Portfolio, Menge, Kerzenintervall und Perioden der SMA](../../../images/shell-emulation-settings.png)

## Wo historische Daten gefunden werden

Zum Beispiel wird [StockSharp.Samples.HistoryData 5.0.3](https://www.nuget.org/packages/StockSharp.Samples.HistoryData/5.0.3) verwendet. Wenn Shell beim ersten Start den Pfad zu diesem Paket eingetragen hat, lassen Sie ihn unverändert. Wenn das Programm auf ein anderes Computer übertragen wurde, prüfen Sie die Verfügbarkeit der Daten dort.

Im Ordner `HistoryData` sollten Sie `B/BTCUSDT@BNBFT/2024_03_01` und die Ordner für die folgenden Märztage finden. Wählen Sie als Stammordner **HistoryData** und als Datenformat **Binary**. Prüfen Sie beide Teile der Instrumentenkennung einschließlich des Handelsplatzcodes nach `@`. Der Datensatz enthält Minutenkerzen und Trades. Sie benötigen keine eigene Datei für jedes Kerzenintervall.

![Ordner der Kursdaten, Zeitraum im März und Binärformat](../../../images/shell-sma-history-00.png)

| Parameter | Was er festlegt |
|---|---|
| **Pfad zur Historie** | der Ordner, aus dem der Durchlauf Kerzen und Ticks liest |
| **Von**, **Bis** | Grenzen des Rücktest-Zeitraums. Im Beispiel vom 1. März bis zum 31. März endet die Berechnung um 00:00 UTC am 31. März. Um den gesamten Tag des 31. März zu einbeziehen, muss die obere Grenze auf den 1. April gesetzt werden |
| **Speicherformat** | in welcher Form die Historie auf der Festplatte liegt |
| **Bei Berührung abgleichen** | die Bedingung für die Ausführung eines Limit-Orders beim Erreichen seines Preises |
| **Handelsplatzstatus prüfen** | ermöglicht die Prüfung des Handelsplatzstatus bei der Order |
| **Verzögerung** | wie viel Modellzeit vergeht, bevor die Order verarbeitet wird |

## Testen Sie das Ausführungsmodell mit einer Order

![Einstellungen des Ausführungsmodells für die Simulation](../../../images/shell-model-parameters.png)

Um **Bei Berührung abgleichen** zu überprüfen, muss bereits eine Limit-Order im Warteschlangenbestand vorhanden sein. Im Beispiel beträgt der beste Bietpreis im Orderbuch 99 und der beste Angebotspreis 101. Eine Limit-Kauf-Order von einem Einheit bei 100 bleibt im Warteschlangenbestand. Ein Sekunde später erfolgt ein Handel bei 100, und eine Sekunde später erfolgt ein Handel bei 99.

| Bedingung | Wenn eine Buy-Order zum Preis 100 ausgeführt wurde |
| --- | --- |
| Ausführung bei Berührung aktiviert | Beim ersten Umsatz zum Limitkurs |
| Ausführung bei Berührung deaktiviert | Beim zweiten Umsatz, als der Marktpreis unter das Limit fiel |

Wenn Sie sofort einen Kaufoptionen bei 101 oder 102 platzieren, trifft sie auf eine Verkaufsoption bei 101 und wird in beiden Modi bei 101 ausgeführt. Diese Order ist praktisch zum Testen zweier weiterer Einstellungen. Ändern Sie sie nacheinander.

- Im Feld **Verzögerung** wird drei Sekunden eingestellt. Im Beispiel wird die Order um 00:00:00 UTC gesendet. Der nächste Ereignis in der Geschichte tritt fünf Sekunden später auf. Die Ausführung im **Eigene Trades** erfolgt um 00:00:03 UTC. Die Verzögerung wird durch die Simulationszeit gemessen.
- **Handelszustand prüfen** aktivieren. Wenn die Level 1-Daten für das Instrument eine Handelspause vor der Order anzeigen, lehnt die Emulator die Order ab. Öffnen Sie **Aufträge** und prüfen Sie den Ablehnungsgrund. Dieser Test erfordert historische Daten, die Instrumentenzustandsmeldungen enthalten.

## Durchlauf

Klicken Sie auf die grüne Start-Taste. Auf der **Chart**-Registerkarte finden Sie den Schnittpunkt der gleitenden Mittelwerte und vergleichen Sie ihn mit dem Handelsmarker. Der Ausführungspreis kann vom Käsepreis abweichen, bei dem das Signal erzeugt wurde.

![Kerzen und Ausführungen an den Kreuzungspunkten](../../../images/shell-backtest-chart-00.png)

Für einen langfristigen Moving Average werden 80 abgeschlossene Kerzen benötigt. Bei einem Intervall von 15 Minuten entspricht dies 20 Stunden kontinuierlicher Historie. Die ersten Kerzen erscheinen vor der Bereitschaft des langfristigen Moving Average. Wenn es während der gesamten Periode keine Handelsaktionen gibt, überprüfen Sie die Datumsangaben, den Handelsplatzcode, den Basisordner und das Format der Datenspeicherung.

## Wie Gewinn überprüft wird

Zur Rechnungsabwicklung werden die Ergebnisse abgeschlossener Handelspositionen zu einem bestimmten Zeitpunkt genommen, die Wertminderung der offenen Position hinzugefügt und einmal die Gebühren abgezogen. Im Shell mit dem kombinierten Panel **Statistik · P/L** werden die Tabelle und die Kurve nebeneinander angezeigt.

Das Ergebnis für diesen Lauf beträgt **16 254,20 + 245,70 − 161,07 = 16 338,83**. Bei einem Anfangskapital von 10 Millionen entspricht das gerundet 0,16 %. Wer nur abgeschlossene Geschäfte vergleicht, lässt die offene Position außer Acht. Um eine einzelne Linie zu betrachten, deaktivieren Sie die übrigen Kontrollkästchen in der Legende.

![Nettogewinn und Endpunkt der Kurve im selben Bereich](../../../images/shell-backtest-statistics-00.png)

Im Build aus dem ersten Video-Unterricht mit `StockSharp.Studio.Controls.ViewModels 5.0.8` öffnen sich **Statistik** und **P&L** in separaten Tabs. Die grüne Linie zeigt das Ergebnis abgeschlossener Handelspositionen nach Gebühren, **16 254,20 − 161,07 = 16 093,13**. Eine separate Serie zeigt den Wertveränderung der offenen Position. Vergleichen Sie die Legendenwerte für den gleichen Tag, insbesondere wenn die endgültige Position nicht null ist.

![Gewinn- und Verlustkurve der SMA](../../../images/shell-sma-curve-00.png)

## Wie eine Ausführung überprüfen

Unter **Aufträge** finden Sie die erforderliche Operation nach Zeit und Nummer. Vergleichen Sie das Volumen mit dem Rest. Eine Order kann in mehreren Handelsaktionen ausgeführt werden.

![Erste Marktorder mit Menge, Restmenge und Status](../../../images/shell-sma-orders-00.png)

In **Eigene Trades** finden Sie die gleiche Ordernummer. Vergleichen Sie den aktuellen Preis und die Menge jedes Handelsvorgangs mit den Markierungen auf dem Diagramm.

![Erste Ausführungen am 2. und 3. März mit Ordernummern](../../../images/shell-sma-trades-00.png)

Bei der ersten Ausführung am 2. März um 06:45 verkaufte der Roboter eine Einheit zu 62 209,40. Am 3. März um 06:30 kaufte er zwei zu 62 083,90. Eine Einheit schloss die Short-Position, die andere eröffnete eine Long-Position. Vor Gebühren betrug das Ergebnis des geschlossenen Teils **(62 209,40 − 62 083,90) × 1 = 125,50**. Den tatsächlichen Kurs finden Sie bei der Ausführung. In der Zeile der Marktorder steht null.

## Wie die Provision überprüfen

Für die integrierte SMA-Strategie legt die Methode `BuiltInStrategies.TryGetCommissionPerTrade` eine Provision von 4,13 pro Trade fest. Im Abschnitt **Provisionen** der Emulator-Einstellungen wird die Anzahl der **zusätzlichen** Regeln angegeben. Für 39 Trades ohne zusätzliche Regeln wurde eine Provision von 39 × 4,13 = 161,07 berechnet.

1. Klicken Sie auf das Lineal in der Zeile **Provisionen**. Wählen Sie **Trade**, klicken Sie auf **+**, und wählen Sie die neue Zeile aus.
2. Legen Sie eine feste Provision von 1 und einen Mindestbetrag von null fest. Die Regel **Trade** zählt eine Ausführung mit Volumen 2 einmal. Für die volumenabhängige Berechnung gibt es den eigenen Typ **Trade (Volumen)**.
3. Klicken Sie auf **OK** und führen Sie den Test für den gleichen Monat aus. Vergleichen Sie die Anzahl der Ausführungen, dann die Zeile **Provision** auf dem **Statistik**-Tab.

![Feste Provision von einer Einheit pro Ausführung](../../../images/shell-sma-commission-00.png)

Die Anzahl der Handelsvorgänge blieb bei 39. Die Gebühr stieg auf **39 × (4,13 + 1) = 200,07**. Setzen Sie die ursprünglichen Einstellungen vor dem nächsten Übungsabschnitt wieder zurück.

## Wie die Risikoregeln überprüfen

Für eine SMA mit Volumen 1 öffnet der erste Fill eine Position von einem Einheit. Um von einer kurz zu einer langen Position zu wechseln, ist ein Kauf von zwei Einheiten erforderlich. Dieses Beispiel ermöglicht es Ihnen, die Volumenbegrenzung eines **Auftrags** zu überprüfen.

1. Nach dem Kontrolltest öffnen Sie **Einstellungen → Risiken**. Wählen Sie in der unteren Liste **Ordervolumen** aus und klicken Sie auf **+**.
2. Setzen Sie das Volumen auf 2 und die Aktion **Handel stoppen**. Ein Nullwert deaktiviert die Volumenprüfung. Ein positiver Schwellwert beinhaltet die Grenze selbst.

![Handel bei Orders ab zwei Einheiten anhalten](../../../images/shell-risk-limit-00.png)

3. Wiederholen Sie den Test mit den ursprünglichen Einstellungen für März. In unserem Rücktest wurde die erste Verkaufsorder ausgeführt. Für die anschließenden Kaufversuche von zwei Einheiten in der **Status**-Spalte erschien **Fehler**.

![Ausgeführte Verkaufsorder und abgelehnte Umkehrorders](../../../images/shell-risk-orders-00.png)

4. Vergleichen Sie **Eigene Trades**, **Position** und [den Log](log.md). Statt 39 Ausführungen bleiben nur eine Verkauf und 38 Warnungen übrig. Die Position bleibt gleich −1. Die ausgewählte Aktion hat die Position nicht selbst geschlossen.
5. Um zu den Anfangsbedingungen zurückzukehren, wählen Sie die hinzugefügte Regel aus und klicken Sie auf das rote Kreuz rechts neben dem Pluszeichen. Führen Sie den Rücktest erneut aus.

## Zwei Handelsroboter vergleichen

Klicken Sie erneut auf **+** und wählen Sie **StairsTrend**. Wenn nur eine Zeile sichtbar ist, ziehen Sie die untere Grenze der Tabelle nach unten. Für jeden Roboter einzeln überprüfen Sie das Instrument, die Menge, den Kerzenintervall, die Datumsangaben, die Gebühren und die Risikoregeln. Führen Sie die Zeilen nacheinander aus, um die Ergebnisse zu überprüfen.

![Zwei unabhängige Durchläufe mit eigenen Zählern](../../../images/shell-two-runs-00.png)

Sparen Sie die Ergebnisse jedes Rücktests. Führen Sie dann beide Strategien gleichzeitig aus. Wechseln Sie zwischen ihren Zeilen, um die Diagramme und **Eigene Trades** anzuzeigen. Mit identischen Anfangsdaten müssen die ausgeführten Handelsaktionen jedes Roboters mit den separaten Rücktest-Ergebnissen übereinstimmen.

![Ergebnisse von SMA und StairsTrend im selben Arbeitsbereich](../../../images/shell-simultaneous-check.png)

| Strategie | Anzahl der Handelsvorgänge | Endposition | Ergebnis inkl. Gebühren |
| --- | ---: | ---: | ---: |
| SMA mit Perioden 80 und 30 | 39 | −1 | 16 338,83 |
| StairsTrend mit einer Folgenlänge von 3 | 203 | −1 | −2 591,89 |

Bei zwei parallelen Rücktests auf historischen Daten von März stimmen die Zeit, Richtung, Preis und Volumen jedes Handelsvorgangs mit den Ergebnissen der einzelnen Rücktests überein. Bei Wiederholung werden diese Felder verglichen, selbst wenn die Endzähler übereinstimmen.

Der Portfoliename ist in beiden Zeilen gleich, `backtest`. Jeder Roboter in diesem Beispiel verfügt über einen eigenen Anfangs余额 von 10 000 000. Die Endbalanzen können nicht zusammengezählt werden, da die Ergebnisse auf einem einzigen Konto basieren.

## Ein Signal aus einem Index erzeugen

Wählen Sie **SMA Index**. Im Feld **Indexausdruck** geben Sie `BTCUSDT@BNBFT + TONUSDT@BNBFT` ein. Für dieses Beispiel müssen die historischen Daten für beide Verträge in derselben Ordner vorhanden sein und die gleichen Zeitperioden abdecken.

![SMA-Index-Einstellungen mit Summe zweier Preise](../../../images/shell-index-00.png)

Durchschnitte werden auf Basis der Summe der Preise berechnet. Sobald ein Signal erkannt wird, legt das Roboter getrennte Aufträge für jede Komponente des Index ab. In **Eigene Trades** prüfen Sie die Auftragsnummern, Zeitstempel, Richtungen und Auftragsnummern. Im angegebenen Test wurden 94 Ausführungen ermittelt, zwei pro jedes der 47 Signale. Bei teilweisen Ausführungen kann die Anzahl der Zeilen pro Signal variieren.

![Zwei gleichzeitige Verkäufe mit verschiedenen Ordernummern](../../../images/shell-index-fills-00.png)

Aktualisierungen für zwei Instrumente können in unterschiedlichen Minuten eintreffen. Zum Beispiel war am 2. März 2024 um 08:02 UTC Preisdaten für BTCUSDT verfügbar, während für TONUSDT in dieser Minute keine Aufzeichnung existierte. Bei manueller Prüfung darf keine Nullwert-Ersatzdaten für fehlende Werte verwendet werden. Für die 80. Kerze des Index war die Öffnungszeit 08:15 UTC, der letzte Wert erreichte um 08:16, und die Strategie verarbeitete die Kerze um 08:17. Passen Sie die Signale an die Verarbeitungszeiten an und prüfen Sie getrennt die Ausführungen für jedes Vertragsinstrument.

Wenn Kerzen an die obere Kante des Diagramms gedrückt werden, deaktivieren Sie das **Trade**-Flag in der Legende. Die Preise zweier Verträge unterscheiden sich erheblich, und die Handelsmarkierungen werden bei der Berechnung der Gesamtskala berücksichtigt. Die Ausführungsliste bleibt erhalten.

![Indexkerzen und zwei gleitende Durchschnitte](../../../images/shell-index-scale-00.png)

## Siehe auch

[Optimierung](optimization.md)

[Echtzeit](real_time.md)
