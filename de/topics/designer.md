# Designer

**Designer** ist eine Anwendung zum Erstellen von Handelsstrategien, für Rücktests mit historischen Daten und zum Verwalten von Strategien im Live-Handel. Designer unterstützt zwei Arten der Strategieerstellung:

1. [Visueller Designer](designer/strategies/using_visual_designer.md) erfordert keine Programmierkenntnisse. Strategien werden durch Kombinieren von Blöcken und Verbinden mit Linien aufgebaut, sodass der gesamte Ablauf visuell dargestellt wird.
2. [Codebasierte Strategien](designer/strategies/using_code.md) richten sich an erfahrene Programmierer. Strategien, die in **C#**, **F#** oder **Python** geschrieben sind, laufen in der Regel schneller als visuelle Strategien und sind nicht durch die verfügbaren visuellen Blöcke begrenzt. Sie können Strategien direkt in **Designer** oder in einer C#-Entwicklungsumgebung wie **Microsoft Visual Studio** schreiben und dabei die Bibliothek [API](api.md) für die professionelle Entwicklung von Handelsalgorithmen verwenden.

![Designer Bildschirmfoto](../images/stocksharp-overview.png)

## Erste Start ohne Verbindung

Um sich mit dem Designer vertraut zu machen, öffnen Sie ein [vorbereitetes Diagramm](designer/videos/beginning.md) und führen Sie es auf der [lokale Historie](designer/market_data_storage.md) aus. Wenn Sie die Eintrittsregeln ändern möchten, erstellen Sie zunächst eine [Kopie](designer/user_interface/schemas.md). Auf diese Weise bleibt die ursprüngliche Strategie für den Vergleich verfügbar.

## Empfohlene Inhalte

[Designer installieren](designer/installing_designer.md)
