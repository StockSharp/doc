# Import

Der Designer ermöglicht den Import jeder Art von Daten: Strategien, Blöcke und Indikatoren. Es gibt mehrere Möglichkeiten zum Import:

- Klicken Sie im Panel **Schemata** mit der rechten Maustaste auf den Strategieordner und wählen Sie im erscheinenden Menü **Importieren**.
- Drücken Sie im Tab **Allgemein** die Schaltfläche **Importieren** und wählen Sie im erscheinenden Menü **Strategie**, **Eigenes Element** oder **Indikator**:

![Designer Strategien importieren 00](../../../images/designer-import-strategies-00.png)

Wenn Namen übereinstimmen, empfiehlt der Designer die Auswahl einer Aktion.

![Designer Strategien importieren 01](../../../images/designer-import-strategies-01.png)

## Neue Importierung des gleichen Diagramms

Um beide Optionen zu bewahren, wählen Sie **Hinzufügen**. In dem neu erscheinenden Feld geben Sie einen anderen Namen an und bestätigen die Importierung. Wählen Sie **Überschreiben**, wenn Sie eine bestehende Option ersetzen möchten.

Prüfen Sie das **Schemas**-Verzeichnis. Zum Beispiel nach dem Neuimportieren eines unabhängigen Schemas erscheinen ein benutzerdefinierter Block, zwei Strategien und ein gemeinsamer Block. Beachten Sie dies vor der Bearbeitung des Quellcodes.

Öffnen Sie beide Diagramme und überprüfen Sie die Verbindung an der Eingabe des Blocks. Legen Sie einen Breakpoint an der Ausgabe fest und führen Sie einen Rücktest aus. Wenn die Strategie ohne Erzeugung von Werten geladen wird, überprüfen Sie das Instrument, den Datumsbereich und den Pfad zu den historischen Daten.
