# Ausführungen

Die Trades-Komponente in Terminal zeigt ausgeführte Strategiegeschäfte und ihre Details. Die gemeinsame Komponenten-Anleitung beschreibt die Tabelle dieser Geschäfte.

Siehe

[Ausführungen](../../../designer/user_interface/components/trades.md)

## Wie Ausführungen mit einer Order verknüpfen

In der Tabelle mit den Orders finden Sie die Nummer der gewünschten Operation und den verbleibenden Betrag. Für Ihre eigenen Handelsvorgänge wählen Sie das gleiche Portfolio und das gleiche Instrument aus. Finden Sie alle Ausführungen für eine Order und vergleichen Sie deren Nummern. Zwei unterschiedliche Handelsvorgänge können dieselbe Zeit bis auf die Millisekunde haben.

Beim Umkehrbeispiel wird eine Verkaufsoption von 0,006 in zwei Teilen ausgeführt: 0,0012 und 0,0048. Beide Linien sind erforderlich, um die Position zu berechnen. Wenn mehrere Preise beteiligt sind, wird der durchschnittliche Ausführungspreis durch Division der Summe der Produkte aus Preisen und Volumen durch das Gesamtvolumen erhalten. Überprüfen Sie das Ergebnis gegenüber [der Position](positions.md).
