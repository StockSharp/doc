# Genetik

Der **Designer** unterstützt Optimierung sowohl mit der [Brute-Force-Methode](brute_force.md) als auch auf Basis genetischer Algorithmen. Genetische Optimierung beschleunigt den Prozess zum Finden optimaler Parameter erheblich.

Um die **Genetisch**-Optimierung zu aktivieren, müssen Sie:

- den Modus wechseln:

  ![Genetik 00](../../../images/designer-optimization-genetic-00.png)

- die Optimierungsparameter festlegen:

  ![Genetik 01](../../../images/designer-optimization-genetic-01.png)

- als Zielfunktion (Fitness) können Sie eine erweiterte Formel angeben:

  ![Genetik 02](../../../images/designer-optimization-genetic-02.png)

  Beispielsweise können Berechnungen nicht nur nach **Gewinn**, sondern auch relativ zu dessen **Maximaler Drawdown** durchgeführt werden. Verfügbare mathematische Funktionen sind ähnlich wie im Block [Formel](../strategies/using_visual_designer/elements/common/formula.md).

> [!TIP]
> Optimierung über Genetik ist nicht deterministisch. Daher ist es anders als bei der [Brute-Force-Suche](brute_force.md) unmöglich, die genaue Anzahl der Iterationen und damit die erforderliche Gesamtzeit zu bestimmen.

## Vergleich mit der umfassenden Suche

Für die gleichen neun Paare wird eine Bewertung als Nettoertrag nach Abzug des absoluten maximalen Drawdowns zugewiesen. Für das Paar 10 und 30 ergibt sich ein Ergebnis von 0,16 mit einem Drawdown von 0,25, was eine Bewertung von −0,09 ergibt. Bei der Vergleich von zwei Rücktests werden beide Koordinaten des Paares berücksichtigt.

Die Suche prüft eine Teilmenge der Kombinationen. Die Kombination 15 und 30 kam in beiden Übungsläufen nicht vor, obwohl sie bei der [vollständigen Suche](brute_force.md) den höchsten Nettogewinn erzielte. Prüfen Sie bei einem kleinen Raster alle Kombinationen. Reservieren Sie einen eigenen Zeitraum für den Test mit anderen Daten.

![Einstellungen der genetischen Suche und Bewertungsformel](../../../images/designer-genetic-score.png)
