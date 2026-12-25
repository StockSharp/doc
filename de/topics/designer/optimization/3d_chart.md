# Dreidimensionales Berichtsformat

Optimierungsergebnisse können als 3D-Chart angezeigt werden. Wechseln Sie dazu im Ergebnisbereich zum Tab Diagramm:

![Designer Optimierungsdiagramm 00](../../../images/designer-optimization-chart-00.png)

Der Chart kann in einer dreidimensionalen Projektion dargestellt werden, das heißt, er kann nur 3 Dimensionen aufnehmen. Wenn die Optimierung daher über 4 oder mehr Parameter erfolgt, müssen Sie zum Anzeigen der Ergebnisse die Dimensionen für X und Y ändern.

Die Dimension für Z muss immer numerisch sein, anders als X und Y, bei denen Dimensionen beispielsweise nach [Instrumenten](portfolio_optimization.md) gewählt werden können.

## Wie man einen Punkt ausliest

Wählen Sie zwei gleitende Mittelwerte für die Perioden X und Y. Weisen Sie die Koordinatenpunkte einer Zeile in der Tabelle zu. Ändern Sie nur den Indikator der Z-Achse. Im Beispiel für die Kombination 15 und 30 beträgt der Nettoertrag 0,36, der maximale Ertrag 0,51 und der maximale Drawdown 0,16. Die numerischen Werte der Achsen werden nach Größe angeordnet, unabhängig von der Sortierung der Zeilen.

Halten Sie die linke Maustaste und ziehen Sie, um die Oberfläche zu drehen. Scrollen Sie zum Zoomen und drücken Sie **Home**, um die ursprüngliche Ansicht wiederherzustellen. Das gleiche Parameterpaar wurde am nächsten Tag −0,32 zurückgegeben. Um zu testen, wie gut das Ergebnis hält, halten Sie die Parameter auf dem Validierungszeitraum fest.

![Nettogewinn als Fläche über zwei Durchschnittsperioden](../../../images/designer-optimization-surface.png)
