# Optimierung

Die Registerkarte **Optimierung** wählt die Parameter einer Strategie durch Durchlaufen aus: Sie startet dieselbe Strategie auf derselben Historie so oft, wie es Kombinationen von Parametern gibt, und zeigt das Ergebnis jedes Laufs.

![Registerkarte Optimierung von Shell](../../../images/shell-optimization-00.png)

Die Optimierung ist nur im Bereich [Emulation](emulation.md) verfügbar. Im Bereich [Echtzeit](real_time.md) gibt es diese Registerkarte nicht: Auf einer Live-Verbindung lassen sich Parameter nicht durchlaufen.

## Was durchlaufen wird

Die Parametertabelle führt die Parameter der ausgewählten Strategie auf, die durchlaufen werden können. Ein Parameter nimmt am Durchlaufen nur teil, wenn er mit einem Häkchen markiert ist; für einen markierten werden Anfang, Ende und Schritt festgelegt. Was genau eingegeben werden kann, hängt vom Typ des Parameters ab: Eine ganze Zahl hat ganzzahlige Werte, ein boolescher Wert nur zwei Werte.

Rechts neben den Schaltflächen werden die Grenzen des Durchlaufens festgelegt:

| Feld | Was es festlegt |
|---|---|
| **Läufe** | wie viele Läufe höchstens ausgeführt werden; 0 bedeutet ohne Begrenzung |
| **Batch** | wie viele Läufe gleichzeitig ausgeführt werden |

Die Anzahl der Kombinationen wird neu berechnet, während Parameter markiert werden, sodass im Voraus zu sehen ist, was das Durchlaufen ergibt.

## Verlauf des Durchlaufens

Die Schaltfläche **Optimierung** startet das Durchlaufen, **Abbrechen** stoppt es. Die Statuszeile sagt, was gerade geschieht: Das Durchlaufen wird geplant, so und so viele Läufe werden ausgeführt, das Durchlaufen wurde nach so und so vielen Läufen gestoppt, das Durchlaufen hat keinen einzigen Lauf ergeben. Der Balken daneben zeigt, wie viel bereits durchlaufen ist.

## Ergebnis

Das Ergebnis wird auf drei Arten gleichzeitig angezeigt:

- eine Tabelle, in der jede Zeile ein Lauf mit seinen Parameterwerten, dem Endgewinn und der Equity-Kurve ist;
- eine Fläche über zwei ausgewählten Parametern;
- dieselbe Fläche als Heatmap.

Die Auswahl einer Zeile in der Tabelle zeigt die Equity-Kurve dieses Laufs.

## Wie man einen abgeschlossenen Rücktest von einem unterbrochenen unterscheidet

Zur schnellen Überprüfung stellen Sie den langen gleitenden Durchschnitt auf 80 ein. Markieren Sie nur den kurzen, und legen Sie den Bereich von 10 bis 40 mit einem Schritt von 10 fest. Dies ergibt vier Kombinationen. Legen Sie **Batch** auf 1 fest, damit die Werte sequentiell überprüft werden. Änderungen der Batch-Größe beeinflussen die Anzahl der Kombinationen nicht.

Den Rücktest während des zweiten Durchgangs unterbrechen. Neben der Tabelle ist ersichtlich, wie viele Varianten vollständig berechnet wurden. In diesem Beispiel wurde eine von vier Berechnungen abgeschlossen.

![Periode des kurzen gleitenden Durchschnitts von 10 bis 40 in Zehnerschritten](../../../images/shell-optimization-stop-settings.png)

Auf der **Ergebnisse**-Registerkarte zeigt die erste Variante 100 % in der Spalte **Fortschritt**, während die zweite auf 14 % feststeht. Der Prozentsatz hängt vom Zeitpunkt ab, zu dem **Rückgängig machen** geklickt wird. Die Zeile für die zweite Variante zeigt Ergebnisse nur für den Teil der Geschichte, der bereits verarbeitet wurde.

![Erster Durchlauf beendet, zweiter unterbrochen](../../../images/shell-optimization-interrupted.png)

Wiederhole die Ausführung über den gleichen [Emulationszeitraum](emulation.md) ohne Unterbrechung. Mit einem kurzen Moving Average von 20 Kerzen betrug das maximale Gewinnzeitpunkt der Unterbrechung 5 423,12. Im vollständigen Lauf erreichte er 17 269,92. Das Netto-Gewinn am Ende des Laufs betrug 10 340,55.

Vergleichen Sie das gleiche Maß über abgeschlossene Laufe. Von den vier Varianten erzielte die Periode 30 den höchsten Nettoertrag, 16 338,83.

## Wie zwei gleitende Mittelwerte vergleichen

Öffnen Sie [Beispiel für SMA auf Binance-Geschichte](emulation.md). Für die Parameterauswahl geben Sie **Von** und **Bis** als 1. März und 16. März 2024 an. Für eine separate Überprüfung lassen Sie den Zeitraum vom 17. März bis 31. März aus. Entfernen Sie die zusätzliche Kommissionregel aus der vorherigen Übung.

| Parameter | Von | Bis | Schritt | Werte |
|---|---:|---:|---:|---:|
| Langes MA | 40 | 120 | 20 | 5 |
| Kurze MA | 10 | 30 | 10 | 3 |

1. Sobald der kurze Moving Average unter 40 liegt, werden die Linien 40 und 40 eingebunden. Es gibt keine Schnittpunkte zwischen zwei identischen Linien. Daher wird der kurze Moving Average auf 30 begrenzt.
2. Stellen Sie sicher, dass die Anzahl der Iterationen unter der Tabelle auf **15** gesetzt ist. Behalten Sie das Feld **Läufe** bei 0 und setzen Sie das Feld **Batch** auf 1 für eine sequentielle Ausführung.
3. Klicken Sie auf **Optimierung**. Warten Sie auf die Abschluss aller Rücktests.

![SMA-Parameterbereiche und abgeschlossene Optimierungsläufe](../../../images/shell-sma-search-00.png)

Scrollen Sie die Tabelle nach rechts, sortieren Sie die Spalte **Nettogewinn** nach absteigender Reihenfolge und markieren Sie die erste Zeile. Keinen zum Anfang der Tabelle zurück, um die Perioden zu lesen. Die Spalte **Maximaler Gewinn** zeigt den maximalen Wert während des Rücktests. Auf Grund dessen können Sie eine alternative Order festlegen.

Öffnen Sie **Chart** und wählen Sie die gleiche Metrik **Nettogewinn** für die Achse Y. Gehe zu **Heatmap**. In der unteren Zeile finden Sie die Spalten 80 und 60. Jedes Feld entspricht einem Paar von Parametern.

![Nettogewinn nach langer und kurzer Durchschnittsperiode](../../../images/shell-sma-heatmap-00.png)

## Test auf einem anderen Datumsbereich

Beheben Sie beide Szenarien bis zu neuen Ergebnissen angezeigt werden. Verschieben Sie **Bis** auf den 31. März und stellen Sie **Von** auf den 17. März. Für den langen gleitenden Durchschnitt legen Sie Grenzwerte bei 60 und 80 mit einem Schritt von 20 fest. Für den kurzen gleitenden Durchschnitt geben Sie 30 in beide Felder an. Dies führt zu zwei Rücktests. Vergleichen Sie die Zeilen nach Parameterwerten, da die Reihenfolge der Ergebnisse verändern kann.

![Zwei Kontrollläufe mit derselben kurzen Periode](../../../images/shell-sma-validation-00.png)

| Lang / Kurz | Netto-Gewinn bei Auswahl | Netto-Gewinn bei Validierung | Maximaler Verlust bei Validierung |
|---|---:|---:|---:|
| 80 / 30 | 7 282,60 | 8 963,50 | 5 686,60 |
| 60 / 30 | 6 980,00 | 4 243,80 | 7 559,00 |

Dies sind die Werte aus der Tabelle spezifischer Shell-Rücktests. Nur ein Zeitraum wurde geändert, weshalb in dieser Version die Oberfläche keine zweite Achse besitzt und die Wärmeabbildung möglicherweise leer bleibt. Siehe die **Ergebnisse**-Registerkarte.

Jede Ausführung beginnt mit dem Neuberechnen der Mittelwerte von Grund auf und ohne Übertragung der Positionen aus der vorherigen Ausführung. Es ist nicht möglich, zwei Summen zu addieren, um das Ergebnis eines kontinuierlichen März-Rücktests zu erhalten. In dieser Übung wurde bereits der gesamte Monat in der ersten Lektion zum Emulation betrachtet. Für eine unabhängige Validierung einer neuen Strategie sollte ein Zeitraum vorgegeben werden, dessen Ergebnisse noch nicht untersucht wurden.

## Siehe auch

[Emulation](emulation.md)
