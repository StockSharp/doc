# Profil und manuelle Wiederherstellung von Daten

## Wo werden die Dateien gespeichert?

Die Avalonia-Version speichert das Profil typischerweise unter **Dokumente → StockSharp → DesignerAvalonia**. Die WPF-Version verwendet **Dokumente → StockSharp → Designer**. Wenn die Avalonia-Ordner nicht existieren, kann das Programm beim Start Daten aus dem bestehenden WPF-Profil migrieren. Programm und Profil befinden sich in unterschiedlichen Verzeichnissen. Für [Aktualisierung](../update_to_the_new_version.md) verwenden Sie den Installer.

| Datei oder Ordner | Zweck |
|---|---|
| `Backtest`, `Live`, `Remote`, `Optimization` | Konfigurationen für Rücktests, Live-Handel, remote-Ausführungen und Optimierung |
| `Custom`, `Indicator` | Benutzerdefinierte Elemente und Indikatoren |
| `settings.json` | Layout, Anwendungseinstellungen und Verbindungen |
| `platform_config.json`, `logManager.json` | Plattform-Einstellungen und Protokolldaten |
| `Logs` | Protokolldateien, wenn sie in diesen Ordner geschrieben werden |
| `exchange.csv`, `exchangeboard.csv`, `security.csv` | Handelsplätze, Handelsplattformen und Instrumente |
| `portfolio.csv`, `position.csv` | Portfolio- und Positionsdaten bei Verwendung dieser Dateien |
| `Storage` | Lokale Historie, wenn dies das ausgewählte Speicherverzeichnis ist |

## Eine Konfiguration wiederherstellen

Um die Bezeichnung zu korrigieren, genügt es, die [Beschreibung in der Tabelle](../user_interface/schemas.md) zu bearbeiten. Falls das Kartenobjekt beschädigt ist, wird eine gespeicherte Kopie benötigt.

1. Stoppen Sie die Berechnungen, trennen Sie sich vom Handel und schließen Sie den Designer. Speichern Sie das aktuelle Profil vollständig in einem sicheren Ort. Wenn die Historie getrennt gespeichert ist, notieren Sie den Pfad.
2. Vergleichen Sie die Datei im `Backtest` mit ihrer Sicherungskopie. Überprüfen Sie die externe `Id`, die `Description` und den Namen des Diagramms. Die Identifikator des geschachtelten Zusammensetzungs- und die Konfigurationsidentifikator dienen unterschiedlichen Zwecken.
3. Prüfen Sie die Unterschiede. Wenn die gesamte Datei ersetzt wird, werden frühere Parameter, Verbindungen und Quellcode wiederhergestellt. Wenn sie in ihrer aktuellen Form benötigt werden, speichern Sie beide Versionen getrennt.
4. Wiederherstellen Sie nur die erforderliche Datei unter ihrem ursprünglichen Namen. Nach dem Start überprüfen Sie den Namen und die Eigenschaften der Strategie, die benachbarten Zeilen sowie die Verfügbarkeit der Historie.

![Diagrammname und ID der Komposition in der Konfigurationsdatei](../../../images/designer-configuration-identity.png)

In der Testversion wurde ein Volumen von 25 angegeben, während der tatsächliche Variablenwert 1 betrug. Nach der Wiederherstellung einer Karte aus einer Archivdatei entsprachen beide Werte. Die Arbeitsplatz-Einstellungen wurden nicht ersetzt. Um eine Strategie an eine andere Person zu übergeben, verwenden Sie [Export](../export_import/export.md). Teilen Sie das Profil nicht mit Verbindungsdaten.
