# Arbeiten in einem externen Editor

Sie können eine Strategie in Visual Studio, Rider oder Visual Studio Code entwickeln. Wählen Sie die Methode der Änderungsverbreitung an den Designer.

- **Originaldatei.** Wählen Sie **Allgemein → Importieren → Strategie** aus und öffnen Sie die `.cs`-Datei. Der Designer speichert eine eigene Kopie. Der externe Projektbuild aktualisiert die Datei nicht automatisch.
- **Assembly.** [Importieren Sie die DLL](../../using_dll.md) und wählen Sie den gewünschten Typ aus. Halten Sie vor dem erneuten Kompilieren den Lauf an, ersetzen Sie die Datei unter demselben Pfad und prüfen Sie die Parameter im [DLL-Bereich](../../using_dll/dll_panel.md).

## Zwei Versionen vergleichen

Geben Sie der Orderbuchquelle in der ersten Version den Namen `Book A`. Ändern Sie ihn im externen Editor in `Book B` und kompilieren Sie das Projekt erneut. Im bereits importierten Quellcode bleibt der erste Name bestehen. Importieren Sie die geänderte Datei separat und benennen Sie den neuen Eintrag um. Wechseln Sie zwischen beiden Versionen. Prüfen Sie am selben Orderbuchstand, dass sich die Namen unterscheiden und die Preise übereinstimmen.

Prüfen Sie die Ziel-.NET-Version und die Projektreferenzen gegenüber den installierten Assemblys. Falls ein Kompilierungsfehler `CS0012` auftritt, prüfen Sie den Namen der fehlenden Abhängigkeit in der Compilermeldung. In diesem Beispiel erfordert das Projekt eine Referenz zu `StockSharp.Reporting.dll`.

![Zwei Namen der Orderbuchquelle im externen Editor](../../../../../images/designer-external-editor.png)
