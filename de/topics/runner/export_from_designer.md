
# Export aus dem Designer

**Runner** ermöglicht das Ausführen von Strategien, die im [Designer](../designer.md) erstellt wurden. Dies ist die bequemste Möglichkeit, **Runner** einzurichten, da alle Konfigurationen visuell vorgenommen werden.

So exportieren Sie eine Strategie aus dem [Designer](../designer.md):

- Wählen Sie die gewünschte Strategie in der Baumansicht aus, klicken Sie mit der rechten Maustaste darauf und wählen Sie den Menüpunkt **Runner**:

  ![Designer Runner-Export (1)](../../images/designer-runner-1.png)

- Wählen Sie im geöffneten Fenster einen leeren Exportordner und mindestens eine Verbindung. Bei Bedarf können Sie Benachrichtigungen und Steuerung über [Telegram](../telegram_services.md) einrichten.

  ![Runner-Exportoptionen im Designer](../../images/designer-runner-2.png)

  Das Kontrollkästchen **Warnungen** schaltet Meldungen über den Verlauf des Handels in den darunter ausgewählten Telegram-Kanal ein. Das Kontrollkästchen **Bot** ermöglicht die Steuerung der Strategie über den Telegram-Bot (es ist verfügbar, wenn das Konto Roboter hat), und mit den Kontrollkästchen **Aufträge**, **Trades**, **Positionen** und **Eigenkapital** darunter wird ausgewählt, was der Bot über diese Strategie sendet.

Die folgenden Dateien werden in das ausgewählte Exportverzeichnis kopiert:

- connector.json - eine Datei mit Verbindungseinstellungen
- params.json - eine Datei mit Strategieparametern
- start.bat - eine bat-Datei mit bereits eingetragener Befehlszeile für den schnellen Start von **Runner**
- strategy.json - eine Datei mit der Strategie
- telegram.json - eine Datei mit Einstellungen für die Integration mit [Telegram](../telegram_services.md)
