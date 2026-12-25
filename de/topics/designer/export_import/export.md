# Export

Der Designer ermöglicht den Export jeder Art von Daten: Strategien, Blöcke und Indikatoren. Es gibt mehrere Möglichkeiten zum Export:

- Klicken Sie im Panel **Schemata** mit der rechten Maustaste auf die Strategie, den Block oder den Indikator. Wählen Sie im erscheinenden Menü **Exportieren**.
- Drücken Sie im Tab **Allgemein** die Schaltfläche **Exportieren**:

![Designer Strategien exportieren 00](../../../images/designer-export-strategies-00.png)

Nach dem Drücken von **Exportieren** erscheint je nach Inhaltstyp ein Fenster:

- für ein [Schema](../strategies/using_visual_designer.md):

  ![Designer Strategien exportieren 01](../../../images/designer-export-strategies-01.png)

  - Schema - exportiert das Schema unverändert. Der Modus **Eigenständig** ist für Schemas erforderlich, die eigene Elemente oder Indikatoren verwenden. In diesem Fall werden alle inneren Elemente innerhalb des Strategiediagramms exportiert.
  - Code - konvertiert das Schema in C#-Code.
  - DLL - kompiliere das Diagramm in eine DLL. Der kompilierte Code wird in die Datei gespeichert.

- für [Code](../strategies/using_code.md):

  ![Designer Strategien exportieren 02](../../../images/designer-export-strategies-02.png)

  - Schema - exportiert den Code als JSON-Datei, die sowohl den Code selbst als auch die zum Kompilieren dieses Codes benötigten Referenzen enthält.
  - Code - exportiert den Code unverändert.
  - DLL - Compilieren Sie den Code in eine DLL. Der kompilierte Code wird in die Datei gespeichert.

- für eine [dll](../strategies/using_dll.md) erscheint ein Dateiauswahlfenster.

## Wie man ein Diagramm zu einem sauberen Profil verschiebt

Wenn Ihr Block auf einem anderen Computer nicht verfügbar ist, wählen Sie **Diagramm** und aktivieren Sie **Eigenständig**. Ohne diese Kontrollkästchen kann das Diagramm einen Elementbezug haben, der nur im ursprünglichen Profil existiert. Es ist bequem, die Datei über [Import](import.md) in ein separates Profil zu importieren. Die Struktur sollte sowohl die Strategie als auch das benutzerdefinierte Element anzeigen. Für den Rücktest wählen Sie separat das Instrument und die Historiedatei aus.

Beim Wechsel zu Shell prüfen Sie nach dem Neustart die Parameter. Stellen Sie sicher, dass die ersten Ausführungen nach Zeit, Richtung, Preis und Volumen übereinstimmen. Ein Beispiel für diese Prüfung ist in der [Abschnitt „Diagramm“ im Designer von Shell](../../shell/run_strategies_from_designer.md) bereitgestellt.

## Wie das Exportergebnis überprüft wird

Sparen Sie drei Versionen einer Konfiguration. **Diagramm** ist erforderlich, um zukünftige Bearbeitungen der Blöcke durchzuführen, **Code** dient der Arbeit mit Programmtext, **DLL** ermöglicht die Laden eines vorbereiteten Typs. Prüfen Sie das Diagramm mit benutzerdefinierten Elementen mithilfe der Kontrollkästchen **Eigenständig** in einem separaten Profil.

Vergleichen Sie das ursprüngliche Diagramm mit der kompilierten Quelle und der geladenen Bibliothek. Der Test verwendete die Historie von `BTCUSDT@BNBFT` vom 1. März bis zum Beginn des 4. März 2024. Unter identischen Emulator-Einstellungen und nuller Gebühren erzeugte jede Durchführung 19 Ausführungen, eine endgültige Position von +1 und ein Ergebnis von 375,70. Vergleichen Sie die Seite, den Preis und die Menge jeder Ausführung ebenfalls. Wenn Sie die Tickgröße, die Gebühren oder die Ausführungsregeln ändern, wiederholen Sie den Referenzlauf.

![Export des Diagramms als Quellcode](../../../images/designer-scheme-export.png)

## Siehe auch

[Strategien außerhalb von Designer ausführen](../live_execution/running_strategies_outside_of_designer.md)
