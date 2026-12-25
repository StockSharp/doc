# Ein DLL in Visual Studio und Visual Studio Code debuggen

Visual Studio bietet einen Mechanismus, um sich mit dem Visual-Studio-Debugger an laufende Prozesse anzuhängen. Der Visual-Studio-Debugger wird in der Dokumentation [An laufende Prozesse anhängen](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022) ausführlicher beschrieben. Der Debugging-Prozess wird am Beispiel einer Strategie gezeigt, die im Abschnitt [DLL verwenden](../using_dll.md) hinzugefügt wurde.

1. Um sich an einen Prozess anzuhängen und das Debugging einer DLL-Strategie zu starten, muss diese in den Speicher geladen werden. Die DLL wird nach dem [Hinzufügen der Strategie](../using_dll.md) in den Speicher geladen. Sobald die DLL im Speicher geladen ist, können Sie sich an den Prozess anhängen.

![Designer DLL-Strategie erstellen 01](../../../../images/designer-creation-strategy-dll-01.png)

2. Wählen Sie in Visual Studio **Debuggen -> An Prozess anhängen** aus.

![Designer Debugging eines DLL-Würfels mit Visual Studio 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. Suchen Sie im Dialogfeld **An Prozess anhängen** in der Liste **Verfügbare Prozesse** den Prozess **Designer.exe**, an den Sie sich anhängen möchten.

![Designer Debugging eines DLL-Würfels mit Visual Studio 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

Wenn der Prozess unter einem anderen Benutzerkonto ausgeführt wird, müssen Sie das Kontrollkästchen **Prozesse aller Benutzer anzeigen** aktivieren.

4. Wichtig ist, dass im Fenster **Anhängen an** der Codetyp angegeben ist, der debuggt werden soll. Der Standardparameter **Automatisch** versucht, den zu debuggenden Codetyp zu bestimmen, erkennt ihn aber nicht immer korrekt. Um den Codetyp manuell festzulegen, führen Sie die folgenden Schritte aus.

- Klicken Sie im Feld **Anhängen an** auf **Auswählen**.
- Klicken Sie im Dialogfeld **Codetyp auswählen** auf die Schaltfläche **Diese Codetypen debuggen** und wählen Sie die Typen für das Debugging aus.
- Klicken Sie auf OK.

![Designer Debugging eines DLL-Würfels mit Visual Studio 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. Klicken Sie auf die Schaltfläche **Anhängen**.

6. Setzen Sie in Visual Studio Haltepunkte im Code. Wenn die Haltepunkte rot und rot ausgefüllt sind ![Designer Debugging eines DLL-Würfels mit Visual Studio 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png) (und Studio sich im Debugging-Modus befindet), bedeutet dies, dass die exakte Version der DLL geladen wurde. Wenn die Haltepunkte rot und weiß ausgefüllt sind ![Designer Debugging eines DLL-Würfels mit Visual Studio 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png) (und Studio sich im Debugging-Modus befindet), bedeutet dies, dass die falsche Version der DLL geladen wurde.

7. Im Beispiel wird der Haltepunkt in der ersten Zeile der Methode **public void ProcessCandle(Candle candle)** gesetzt. Wenn die Strategie im [Designer](../../../designer.md) läuft, hält Visual Studio am Haltepunkt an, sobald Kerzenwerte an die DLL übergeben werden. Von dort aus können Sie die Ausführung des Codes verfolgen:

![Designer Debugging eines DLL-Würfels mit Visual Studio 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING]
> Wenn der Code im Debugger angehalten ist, werden alle Prozesse im Programm **Designer** ausgesetzt. Wenn das Programm mit realem Handel verbunden ist, kommt es bei einem längeren Halt im Debugger zu Verbindungsabbrüchen.

## Anhängen von Visual Studio Code

Kompilieren Sie die Bibliothek mit Debugsymbolen. Öffnen Sie den Quellcode dieses Builds und legen Sie die zugehörige `.pdb`-Datei neben die DLL. Laden Sie im Designer die [Strategie aus der Bibliothek](../using_dll.md). Wählen Sie im Editor die Konfiguration zum Anfügen eines Debuggers für verwalteten Code und geben Sie die Prozess-ID der laufenden Designer-Instanz an.

1. Setzen Sie einen Breakpoint auf der ausführbaren Zeile innerhalb des Orderbuch-Handlers und fügen Sie sich zum Prozess hinzu. Überprüfen Sie, ob der Debugger die Symbole geladen hat.
2. Führen Sie einen lokalen Rücktest aus. Beim Pausieren prüfen Sie `book.Bids[0]` und `book.Asks[0]`. Im ersten Beispielbild sind die Preise 305,23 und 305,25.
3. Über die Linie springen mit **F10**, drücken Sie **F5** und vergleichen Sie das nächste Screenshot. Entfernen Sie den Breakpoint und setzen Sie die Ausführung fort, bevor Sie die Verbindung trennen.

Für diese `netcoredbg`-Konfiguration unter Windows verwenden Sie ausschließlich lateinische Buchstaben und Ziffern in den Pfadnamen, die zum Debugger-Executable führen. Wenn ein Breakpoint inaktiv bleibt, überprüfen Sie zuerst den Prozess, die DLL-Pfad und die entsprechende Symboldatei.

![Bestes Kauf- und Verkaufsgebot am Haltepunkt](../../../../images/designer-debugger-depth.png)

## Siehe auch

[Strategien exportieren](../../export_import/export.md)
