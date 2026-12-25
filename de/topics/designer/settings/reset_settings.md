# Einstellungen zurücksetzen

Wenn ein Panel verschwunden ist, öffnen Sie es zunächst über die Leiste oder [wiederherstellen im Arbeitsbereich](../user_interface/workspace.md). Ein vollständiger Reset wirkt sich auf andere Einstellungen aus.

1. Beenden Sie die historischen Tests und trennen Sie die Handelsverbindung. Schließen Sie Designer und sichern Sie den [Einstellungsordner](settings_directory.md).
2. Starten Sie Designer neu. Öffnen Sie auf der Registerkarte **Allgemein** das Menü neben **Einstellungen** und wählen Sie **Einstellungen zurücksetzen**.
3. Mit **Nein** behalten Sie Ihre Anordnung. **Ja** setzt die Einstellungen zurück und startet Designer neu.

![Rückfrage zum Zurücksetzen mit Dateinamen](../../../images/designer-reset-dialog.png)

In der Avalonia-Version wirkt ein Reset auf `settings.json`, Plattform-Einstellungen und Protokollierung. Die Fensterposition, die Zusammensetzung der geöffneten Tabs sowie der Chartzustand können sich ändern. Die Wiederherstellungs-Einstellungen könnten neu konfiguriert werden müssen. Gespeicherte Strategien, benutzerdefinierte Elemente, Indikatoren, das Instrument-Referenz und Historie-Dateien bleiben im Profil. Ein leeres Arbeitsbereich nach dem Neustart bedeutet nicht die Verlust von Diagrammen. Öffnen Sie **Schemas → Rücktest** und wählen Sie die erforderliche Zeile aus.

## Wie Sie Ihre Anordnung wiederherstellen

Designer schließen, die neue Version von `settings.json` separat speichern und die vorherige Datei aus einer Kopie dieses Profils wiederherstellen. Dadurch werden auch andere Einstellungen aus der Datei wiederhergestellt. Bevor Sie neu starten, achten Sie auf die automatischen Verbindungs-Einstellungen. Prüfen Sie den aktiven Dokumenten, die Panelbreiten, den Pfad zur Historie und den Verbindungsstatus.
