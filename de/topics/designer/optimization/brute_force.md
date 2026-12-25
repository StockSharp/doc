# Brute-Force-Optimierung

Um in den Strategieoptimierungsmodus zu wechseln, öffnen Sie auf der Registerkarte **Backtest** die Dropdown-Liste **Öffnen** und wählen Sie **Optimierung**. Das Optimierungsbeispiel wird anhand der SMA-Strategie betrachtet, die [aus Würfeln](../strategies/using_visual_designer/first_strategy.md) erstellt wurde.

![Designer Optimierung 00](../../../images/designer-optimization-00.png)

Im Arbeitsbereich wird ein Tab mit dem Namen Optimierung + 'Strategiename' geöffnet. Der Tab **Optimierung** ist in zwei Bereiche unterteilt: links — was und wie optimiert wird, rechts — das Optimierungsergebnis:

![Designer Optimierung 02](../../../images/designer-optimization-02.png)

- Links oben — **Modus**: **Brute-Force** oder **Genetisch**. Darunter die Tabs: **Parameter** — die Strategieparameter, die [durchlaufen](optimization_parameters.md) werden; **Genetisch** — Einstellungen für [Genetik](genetic.md); **Einstellungen** — Einstellungen der Emulation und des Optimierers selbst, zum Beispiel wie viele Durchläufe gleichzeitig ausgeführt werden (**Parallel**) und wie viele Iterationen zulässig sind (**Iterationen**).
- Rechts — **Fortschritt**: wie viel Zeit vergangen ist, wie viel ungefähr noch bleibt und wie viele der geplanten Iterationen ausgeführt sind. Darunter der Tab **Tabelle**, in der jede Zeile das Ergebnis des Tests der Strategie mit eindeutigen Parametern darstellt, und der Tab **Chart** zur Anzeige der Ergebnisse als [3D-Chart](3d_chart.md).

Das Beispiel prüft je zwei Werte für die beiden SMA-Zeiträume. Im Fortschrittsbereich stehen die abgeschlossenen Iterationen und die geschätzte Restzeit. Die Ergebnistabelle enthält für jede Kombination eine Zeile.

![Designer Optimierung 03](../../../images/designer-optimization-03.png)

## Parametertabelle und Schaltflächen des Panels

In der Parameter-Tabelle zeigt jede Zeile an, wie viele Werte sie erzeugt, wenn die angegebenen **Von**, **Bis** und **Schritt** (Spalte **Anzahl**) verwendet werden, sowie was an der Zeile falsch ist (Spalte **Fehler**) – beispielsweise ein Nullschritt. Unten zeigt es an, wie viele Rücktests die vollständige Parameterkombination erzeugt, und den ersten Fehler, falls vorhanden.

Die Schaltflächen **Start**, **Stoppen** und **Zurücksetzen** befinden sich direkt im Panel des Optimierers, darunter der Fortschrittsbalken des aktuellen Durchlaufs. Die Ergebnistabelle hat die Spalte **Instrument**: das Instrument, auf dem der Durchlauf stattfand.

![Designer Optimierung 04](../../../images/designer-optimization-04.png)

## Die Prüfung von neun Kombinationen

Aktivieren Sie die Perioden für schnelle und langsame gleitende Mittelwerte. Legen Sie die Werte auf 5, 10, 15 und 20, 25, 30 fest. Dadurch entstehen 3 × 3 = 9 Kombinationen. Beibehalten Sie alle anderen Parameter, das Instrument und die Historie unverändert.

Nach Abschluss sortieren Sie die Tabelle nach Nettoertrag. Wiederholen Sie eine Zeile als regulären Rücktest. Für `SBER@MICEX` am 1. April 2025 mit den Perioden 15 und 30 wurde ein Kauf bei 305,28 erfolgt. Der Endpreis von 305,64 mit einer Position von +1 ergibt 0,36. Das Maximum von 0,51 bezieht sich auf einen anderen Zeitpunkt.

![Gewinnkurven für Kombinationen zweier Perioden](../../../images/designer-optimization-results.png)

## Siehe auch

[Rücktestbeispiel](../backtesting/getting_started.md)
