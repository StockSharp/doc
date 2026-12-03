# Benachrichtigungen

Ein Dienst zum Senden von Nachrichten aus Anwendungen (zum Beispiel [Designer](../designer.md) oder einem eigenen benutzerdefinierten Programm) an private und öffentliche Kanäle oder Gruppen im Telegram-Messenger.

Zur Konfiguration:

1. Schließen Sie den [Autorisierungsprozess für den Bot](authorization.md) ab.

2. Erstellen Sie einen Kanal oder eine Gruppe (privat oder öffentlich).

   ![Erstellen eines Telegram-Kanals](../../images/telegram-create-channel.png)
   ![Auswahl des Kanaltyps in Telegram](../../images/telegram-channel-type.png)

3. Fügen Sie den Bot [StockSharpBot](https://t.me/StockSharpBot) hinzu.

   ![Bot zu Telegram hinzufügen](../../images/telegram-add-bot.png)

4. Machen Sie ihn zum Administrator.

   ![Bot als Administrator in Telegram festlegen](../../images/telegram-make-admin.png)

5. Erforderliche Berechtigungen für den korrekten Betrieb.

   ![Berechtigungen für den Telegram-Bot](../../images/telegram-bot-permissions.png)

6. Schreiben Sie das spezielle Wort **activate** in den Kanal oder die Gruppe.

   ![Aktivieren des Kanals in Telegram](../../images/telegram-activate-channel.png)

7. Bei Erfolg erhalten Sie eine Antwort.

   ![Bestätigung der Kanalaktivierung in Telegram](../../images/telegram-channel-activated.png)

Der von Ihnen erstellte Kanal ist nun für Ihre Strategien und Handelsroboter verfügbar:

  - Wenn Sie [Designer](../designer.md) verwenden, klicken Sie in der oberen Leiste auf die Kanalliste:

  ![Benachrichtigungen Bildschirmfoto](../../images/designer-ribbon-channels.png)

  Im angezeigten Fenster sehen Sie Listen aller Kanäle und Gruppen, in denen Sie den Bot aktiviert haben:

  ![Liste der Kanäle in Telegram](../../images/telegram-list-channels.png)

  Durch Drücken der Telegram-Symbolschaltfläche wird eine Testnachricht gesendet. Wenn sie empfangen wird, ist alles korrekt eingerichtet.

  ![Senden einer Testnachricht aus dem Designer](../../images/designer-test-message.png)

  *Im kostenlosen Tarif wird eine Zeile mit Hinweis auf die StockSharp-Website hinzugefügt. In kostenpflichtigen Tarifen wird diese Zeile entfernt.*

Öffnen Sie die Einstellungen einer Live-Strategie und wählen Sie den Benachrichtigungskanal in den Fernsteuerungseinstellungen. Sie können jeder Strategie einen eigenen Telegram-Kanal zuweisen.

![Remote-Einstellungen im Designer](../../images/designer-remote-settings.png)

- In anderen Programmen werden die Einstellungen ähnlich wie im [Designer](../designer.md) vorgenommen. Zum Beispiel können Sie im Programm [Hydra](../hydra.md) die Fehlerprotokollierung für das Herunterladen von Marktdaten konfigurieren, wenn [Hydra](../hydra.md) auf einem Server läuft und Sie zeitnah Informationen über eine nicht funktionierende Verbindung erhalten müssen.
- Bei [Shell](../shell.md) oder [S#](../api.md) können Sie den Code ansehen, der Ihre Strategien mit dem Telegram-Dienst integriert.
