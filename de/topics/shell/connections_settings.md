# Verbindungseinstellungen

Die Verbindungseinrichtung in S# Shell umfasst die Auswahl der Konnektoren und ihrer Verbindungsparameter. Die gemeinsame Designer-Anleitung erklärt das Fenster für Verbindungseinstellungen.

Siehe [Verbindungseinstellungen](../designer/connections_settings.md).

## Einen Konnektor aus NuGet hinzufügen

Suchen Sie das Paket für Ihren Broker oder Ihre Börse auf [NuGet.org](https://www.nuget.org/). Für Pakete aus der privaten StockSharp-Paketquelle fügen Sie `https://nuget.stocksharp.com/x/v3/index.json` als NuGet-Quelle hinzu und richten die Anmeldung ein. [NuGet einrichten](../api/setup.md)

Wählen Sie im NuGet-Paketmanager von Visual Studio oder Rider das Projekt `Shell.Avalonia` und die passende Paketquelle aus. Installieren Sie das gewünschte Paket. Die folgenden Befehle fügen den Konnektor für Interactive Brokers hinzu und starten Shell. Führen Sie sie im Stammverzeichnis des Shell-Quellcodes aus. [Paket für Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Öffnen Sie in Shell die **Verbindungseinstellungen**, klicken Sie auf **+** und wählen Sie den neuen Konnektor aus. Geben Sie die Verbindungsparameter ein. [Konnektoreinstellungen](connections_settings/connector_settings.md)
