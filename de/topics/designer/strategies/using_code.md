# Programmiersprachen

Die [Anleitung zu Editor und Debugger](using_code/editor.md) zeigt, wie Sie eine Strategie mit historischen Daten schrittweise ausführen und ihre Variablen prüfen.

[Designer](../../designer.md) unterstützt drei Programmiersprachen zum Erstellen von Handelsstrategien:

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md)
- [Python](using_code/python.md)

Umfangreiche Strategiebeispiele in C# und Python sind im Ordner [AlgoTrading API](https://github.com/StockSharp/AlgoTrading/tree/main/API) verfügbar. Sie funktionieren alle mit [Designer](../../designer.md).

## C#

C# ist die Hauptsprache für die Entwicklung von Handelsstrategien. Alle Komponenten, Beispiele und der Kerncode sind in C# geschrieben. C# bietet vollständigen Zugriff auf die gesamte Architektur der Plattform [S#](../../api.md).

## F#

F# ist eine funktionale Programmiersprache von Microsoft. Handelsstrategien in F# haben vollständigen Zugriff auf alle API-Funktionen und können sowohl für Tests als auch für Live-Handel verwendet werden.

## Python

Die Python-Integration ermöglicht das Schreiben von Handelsstrategien mit der Programmiersprache Python und erleichtert Python-Entwicklern die Arbeit mit der Plattform.

## Mehrere Blöcke aus einer Kerzequelle liefern

Bei jeder Sprache können Sie Ihr eigenes Element erstellen, kompilieren und es dem **Kerzen**-Ausgang auf dem Diagramm anschließen. Wählen Sie ein Beispiel entsprechend der Aufgabe.

- [C#](using_code/csharp/creating_your_own_cube.md) — leiten den Wert an einen der beiden Ausgänge weiter und prüfen bei zwei Zeitpunkten unterschiedliche Schwellenwerte.
- [F#](using_code/fsharp/creating_your_own_cube.md) — übergeben Sie die Körpergröße der Kerze nur bei Erreichen der Bedingung.
- [Python](using_code/python/creating_your_own_cube.md) — erhalten Sie den Schlusspreis und überprüfen Sie ihn im Debugger.

Bevor Sie beginnen, überprüfen Sie den Eingabetyp. Um den Körper der Kerze zu berechnen, benötigt der Block beide Preise, daher müssen Sie eine vollständige Kerze an ihn anschließen.
