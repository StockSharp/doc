# Shell installieren

[Apps installieren und entfernen](../installer/install_and_remove_apps.md).

## Wie das Build überprüft wird

Starten Sie Shell aus dem Verzeichnis, in dem die Anwendung installiert wurde. Öffnen Sie **Emulation** und klicken Sie auf das grüne **+** im oberen Panel. Im Fenster **Vorlagen** prüfen Sie die letzten paar Zeilen. Im Paket mit dem integrierten Editor werden nach vier vorbereiteten Strategien C#, F# und Python angezeigt.

![Shell-Vorlagen mit ausgewähltem C# und Strategy.cs](../../images/shell-code-templates.png)

Wenn Sie nur vier vorbereitete Strategien sehen, prüfen Sie, welcher Ausführungsdatei der Shortcut zugeordnet ist. In früheren Versionen dieser Vorlagen waren diese Strategien nicht verfügbar. Um die vorbereitete SMA auszuführen, benötigen Sie nur eine Version ohne Editor. Für die Arbeit mit der Debugging-Funktion ist eine Build mit Editor erforderlich.

## Aus Quellcode ausführen

Öffnen Sie das Hauptverzeichnis des Projekts in Visual Studio Code. Im Terminal aus diesem Verzeichnis führen Sie die Befehle für das Avalonia-Projekt aus. Für die Build-Operation ist das .NET 10 SDK erforderlich.

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Prüfen Sie die Diagramme in der laufenden Kopie. Zwei Instanzen von Shell können sich hinsichtlich gespeicherter Verbindungen, Strategien und Kurspfaden unterscheiden. Für [den ersten Test auf Historie](quick_start.md) ist eine Brokerverbindung nicht erforderlich.
