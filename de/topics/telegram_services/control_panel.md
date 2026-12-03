# Bedienfeld

Ein Dienst zur Verwaltung von Handelsstrategien und Robotern über einen Telegram-Bot.

Gehen Sie für die Einrichtung vorher durch den [Autorisierungsprozess für den Bot](authorization.md).

Danach ist der Bot einsatzbereit. Damit der Bot Ihre Strategien sehen kann, müssen Sie anschließend:

 - Bei Verwendung des Programms [Designer](../designer.md) im Cloud-Panel den Fernmodus aktivieren:

  ![Bedienfeld 01](../../images/designer-ribbon.png)

  Alle Strategien, die im Live-Modus laufen, werden automatisch an den Telegram-Bot übertragen, und Sie können sie von Ihrem Telefon aus steuern.

  Wählen Sie in [StockSharpBot](https://t.me/StockSharpBot) den Befehl /apps aus, um eine Liste aller Programme zu sehen:

  ![Bedienfeld 02](../../images/telegram-control-apps.png)

  Nachdem das gewünschte Programm ausgewählt wurde, können Sie die Strategien und ihre Steuerelemente sehen:

  ![Bedienfeld 03](../../images/telegram-control-app.png)

  ![Bedienfeld 04](../../images/telegram-control-strategies.png)

  ![Bedienfeld 05](../../images/telegram-control-strategy.png)

 - Bei Verwendung von [Shell](../shell.md) schalten Sie in der Befehlsleiste des Hauptfensters den Schalter **Ferngesteuert** ein und erlauben die Fernsteuerung in den Einstellungen der benötigten Strategien. Ausführlich ist das im Abschnitt [Fernsteuerung](../shell/remote_control.md) beschrieben.
 - Bei Verwendung von [Hydra](../hydra.md) führen Sie ähnliche Aktionen wie im [Designer](../designer.md) aus. Die Integration mit [Hydra](../hydra.md) ermöglicht das Verwalten des Herunterladens von Marktdaten und das Überwachen quantitativer Statistiken.

  ![Bedienfeld 06](../../images/telegram-hydra.png)
  ![Bedienfeld 07](../../images/telegram-hydra-statistics.png)

 - Bei Verwendung von [S#](../api.md) können Sie die Integration mithilfe des Codes aus [Shell](../shell.md) vornehmen. Da [S#](../api.md) plattformübergreifend ist, können Ihre Roboter auf jedem Betriebssystem laufen.
