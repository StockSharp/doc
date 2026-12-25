# Statistik

Die Komponente **Statistiken** ist eine nach Kategorien gruppierte Tabelle: P/L, Ausführungen, Positionen, Aufträge. Die Statistik hilft, die Korrektheit und die Performance der Strategie zu bewerten. Beispielsweise kann die Beispielstrategie SMA nicht mehr als eine Position haben. Die Statistik hilft außerdem, die Strategie anhand weiterer qualitativer Kennzahlen zu bewerten, zum Beispiel maximaler Drawdown, relativer Drawdown, Recovery Factor usw.

![Statistik Bildschirmfoto](../../../../images/designer-statistics-00.png)

## Warum können mehr Ausführungen als abgeschlossene Handelsoperationen vorliegen?

Im Beispiel mit dem Durchschnittspreis-Crossover wurden zehn Ausführungen erzielt. In den Statistiken sind drei gewinnbringende und sechs verlustbringende abgeschlossene Handelsaktionen aufgeführt. Am Ende des Tests ist die Position nicht null. Die letzte offene Position hat noch keinen Schließen.

Bei diesem Rücktest beträgt das erzielte Ergebnis −0,76, die Positionswertanpassung beträgt +0,95 und die Gebühren sind null. Der Gesamtbetrag beträgt +0,19. Vergleichen Sie dies mit dem letzten Punkt auf dem [Gewinn-Verlust-Diagramm](pnl_equity.md). Bei teilweisen Ausführungen zeigt die Anzahl der Zeilen in der Tabelle „Trades“ allein nicht die Anzahl der abgeschlossenen Positionen.

## Prüfen Sie das Ergebnis einer abgeschlossenen Position

Überprüfen Sie, dass der Kaufvolumen gleich dem Verkaufsvolumen ist und dass die endgültige Position null beträgt. Berechnen Sie das Ergebnis basierend auf Ausführungspreisen und subtrahieren Sie die Gebühren. Vergleichen Sie das mit dem Nettoertrag. Zwei Ausführungen können zu einem abgeschlossenen Handel führen.

Beim Kontrollbeispiel führt der Verkauf von drei Aktien um einen Penny mehr dazu, dass der Wert von 1,39 auf 1,42 steigt, während die Gebühren unverändert bleiben. Um den Abfall des Gewinns zu überprüfen, vergleichen Sie die Werte in identischen Einheiten.

![Nettogewinn, Provision und maximaler Kapitalrückgang](../../../../images/designer-closed-statistics.png)

## Siehe auch

[Debugging](../../backtesting/debugging.md)
