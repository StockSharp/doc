# Optionsdesk

![Optionsdesk Bildschirmfoto 1](../../../../../../images/designer-options-board-00.png)

Der Würfel wird verwendet, um den Optionsdesk anzuzeigen.

Um das **Optionsarbeitsplatz** anzuzeigen, müssen Sie die grafische Komponente **Optionsarbeitsplatz** hinzufügen.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).

![Optionsdesk Bildschirmfoto 2](../../../../../../images/designer-options-board-01.png)

![Optionsdesk Bildschirmfoto 3](../../../../../../images/designer-options-board-02.png)

## Optionskette für einen einzigen Strike

Übergeben Sie die ausgewählten [Optionen](strikes.md) an das Bündel und verbinden Sie die Plattform. Bevor der Start erfolgt, fügen Sie den entsprechenden grafischen Bestandteil hinzu. Nach Erhalt der Liste fordert die Plattform selbst Daten zu ihren Instrumenten.

Berechnen Sie für einen Ausübungspreis den Spread für Call und Put getrennt, jeweils als Briefkurs minus Geldkurs. Im Beispiel ergeben sich 380 und 320. Beschränken Sie die Eingangsliste auf Calls und prüfen Sie, ob die Put-Seite leer bleibt.

![Kauf- und Verkaufsoptionen mit Kursen in der Optionskette](../../../../../../images/designer-option-desk.png)

## Empfohlene Inhalte

[Positionschart](chart_positions.md)
