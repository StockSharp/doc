# Verbindungseinstellungen

Die Verbindungseinrichtung in S# Shell umfasst die Auswahl der Konnektoren und ihrer Verbindungsparameter. Die gemeinsame Designer-Anleitung erklärt das Fenster für Verbindungseinstellungen.

Siehe [Verbindungseinstellungen](../designer/connections_settings.md).

## Verbindung mit Binance Futures Demo

Für [historische Emulation](user_interface/emulation.md) reichen lokale Datendateien. In diesem Beispiel verbindet Shell sich mit dem Binance-Demo-Server, um das Instrumentkatalog- und das Demo-Kontoinformationen herunterzuladen.

1. Im Hauptfenster klicken Sie auf **Einstellungen → +**. Suchen Sie **Binance** im Abschnitt **Kryptowährung** und klicken Sie auf **Hinzufügen**.
2. Nur die erforderliche Zeile aktivieren. Im rechten Panel wird die Kontrollkästchen für **Demomodus** aktiviert. Der identische Link unten im Fenster öffnet die Website. Das Wechseln des Modus toggelt das Kontrollkästchen.
3. In der Liste der **Abschnitte** behalten Sie **Terminkontrakte**. Entfernen Sie Spot, Margin und Inverse Futures, wenn sie ausgewählt wurden. Für die Dauer der Prüfung deaktivieren Sie die automatische Verbindung.

![Demomodus und Terminmarkt vor der Schlüsseleingabe](../../images/shell-binance-demo-00.png)

Im Video-Paket öffnen Sie **Erweiterte Einstellungen**. Vergleichen Sie die Zeilen **Demo-Futures** mit [Binance Testnet-Adressen](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info). In diesen Feldern akzeptiert der Anschluss ausschließlich den Servernamen.

| Einstellungsgruppe | Beispielserver |
|---|---|
| WebSocket-Adressen | `demo-fstream.binance.com` |
| Adressen | `demo-fapi.binance.com` |

![Zwei Demo-Adressen für Futures und eigene Zeilen für weitere Märkte](../../images/shell-binance-servers-00.png)

Wechseln Sie zurück zu **Grundeinstellungen** und tragen Sie unter **Schlüssel** und **Geheimnis** die zusammengehörigen Zugangsdaten eines einzigen Demokontos ein. Verwenden Sie keine Schlüssel des Hauptkontos. Klicken Sie auf **Prüfen** und anschließend auf **OK**. Für die Videoaufnahme kamen die Daten aus einem Testprofil. Beim normalen Start tragen Sie sie in Shell ein.

### Die Verbindung testen, ohne Aufträge zu platzieren

Klicken Sie auf **Verbinden**. Warten Sie, bis die Schaltfläche auf **Trennen** wechselt. Im Abschnitt **Allgemein** prüfen Sie die Anzahl der Instrumente und Portfolios. Das Katalogverzeichnis kann teilweise geladen werden. Vergleichen Sie die Anzahl der Portfolios mit dem ursprünglichen Wert, da vor der Verbindung ein lokales Portfolio zum Testen möglicherweise bereits existiert haben könnte.

Öffnen Sie **Instrumente**, klicken Sie auf **+** und geben Sie `BTCUSDT` in der Suche links ein. Unter den Ergebnissen gibt es Verträge mit einem Datum im Code. Zum Beispiel wählen Sie den genauen Code `BTCUSDT` und den Handelsplatz `BNBFT` aus. In der rechten Tabelle werden die Instrumente angezeigt, die in der Beobachtungsliste enthalten sind.

![Suche nach BTCUSDT-Futures mit Handelsplatzkürzel](../../images/shell-binance-filter-00.png)

## Einen Konnektor aus NuGet hinzufügen

Suchen Sie das Paket für Ihren Broker oder Ihre Börse auf [NuGet.org](https://www.nuget.org/). Für Pakete aus der privaten StockSharp-Paketquelle fügen Sie `https://nuget.stocksharp.com/x/v3/index.json` als NuGet-Quelle hinzu und richten die Anmeldung ein. [NuGet einrichten](../api/setup.md)

Wählen Sie im NuGet-Paketmanager von Visual Studio oder Rider das Projekt `Shell.Avalonia` und die passende Paketquelle aus. Installieren Sie das gewünschte Paket. Die folgenden Befehle fügen den Konnektor für Interactive Brokers hinzu und starten Shell. Führen Sie sie im Stammverzeichnis des Shell-Quellcodes aus. [Paket für Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Öffnen Sie in Shell die **Verbindungseinstellungen**, klicken Sie auf **+** und wählen Sie den neuen Konnektor aus. Geben Sie die Verbindungsparameter ein. [Konnektoreinstellungen](connections_settings/connector_settings.md)

### Prüfen Sie die Installation mit Kraken

Im **Verbindungseinstellungen** klicken Sie auf **+** und geben Sie `Kraken` ein. Wenn der Handelsplatz bereits in der Liste ist, ist es nicht notwendig, das Paket erneut zum Projekt hinzuzufügen.

Wenn die Suche nichts ergibt, prüfen Sie die allgemeine Liste `Shell/common_connectors.props` sowie die Verweise auf Pakete im Anwendungsprojekt. In unserem Beispiel wurde in `Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj` eine Zeile der `ItemGroup` mit Abhängigkeiten hinzugefügt.

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

Bauen Sie das Projekt und starten Sie die aktualisierte Anwendung. Im überprüften Build wurde [StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) wiederhergestellt. Die spezifische Version hängt von der `StockSharpVer`-Eigenschaft und den verfügbaren Versionen im Paketquellen ab.

![Kraken in der Konnektorliste nach dem erneuten Erstellen](../../images/shell-kraken-filter-00.png)

Markieren Sie **Kraken** und klicken Sie auf **Hinzufügen**. Die Parameter des ausgewählten Adapters werden angezeigt. Zu diesem Zeitpunkt können Sie auf **Abbrechen** klicken. Das Paket bleibt in der Anwendung, und die Verbindungszeichenfolge wird nicht gespeichert. Getrennte Anmeldedaten für diesen Handelsplatz sind erforderlich, um den Zugriff auf das Konto zu überprüfen.

![Kraken-Verbindungseinstellungen ohne Zugangsdaten](../../images/shell-kraken-setup-00.png)

### Prüfen, welche Build-Version läuft

Im `obj/project.assets.json` finden Sie den Paketnamen und die Version. Neben der laufenden Anwendung prüfen Sie die gleiche Abhängigkeit in der `.deps.json`-Datei. Im Beispiel für Kraken zeigen beide Listen `StockSharp.Kraken/5.0.199`. Die Eigenschaften des Libraries zeigen jedoch `5.0.0`.

Wenn die Liste der Verbindungen nicht geändert wurde, prüfen Sie den Startpfad, die Build-Konfiguration und den DLL-Prüfsummenwert im Programm- und Paketverzeichnis für die gleiche Plattform. Falls Abweichungen gefunden werden, neu compilieren Sie die Anwendung in einem leeren Ordner. Die Anwesenheit eines Adapters in der Liste und der Zugriff auf das Konto werden getrennt überprüft.
