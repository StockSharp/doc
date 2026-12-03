
# Verbindung einrichten

Zusätzlich zum [Exportieren von Einstellungen über Designer](export_from_designer.md) bietet **Runner** die Möglichkeit, das Programm über seine Konsolenoberfläche zu konfigurieren. Führen Sie dazu das Programm mit dem Befehl **setup** aus:

```cmd
stocksharp.studio.runner setup
```

Ein Menü erscheint:

![Verbindung einrichten 1 (1)](../../images/runner-setup-1.png)

Wenn Sie den Menüpunkt Verbindungen auswählen, wechselt das Programm in den Modus zur Einrichtung des Connectors:

![Verbindung einrichten 2 (1)](../../images/runner-setup-2.png)

Hier können Sie entweder eine zuvor gespeicherte Verbindung bearbeiten oder eine neue erstellen:

![Verbindung einrichten 3 (1)](../../images/runner-setup-3.png)

Nach Auswahl des erforderlichen Typs der neuen Verbindung wechselt das Programm in das Bearbeitungsmenü für deren Einstellungen:

![Verbindung einrichten 4](../../images/runner-setup-4.png)

Für [Binance](../api/connectors/crypto_exchanges/binance.md) müssen die Haupteinstellungen eingegeben werden:

![Verbindung einrichten 5](../../images/runner-setup-5.png)

![Verbindung einrichten 6](../../images/runner-setup-6.png)

![Verbindung einrichten 7](../../images/runner-setup-7.png)

Um die Richtigkeit der eingegebenen Daten zu prüfen, wählen Sie **Prüfen**:

![Verbindung einrichten 8](../../images/runner-setup-8.png)

Die Verbindungsprüfung wird gestartet:

![Verbindung einrichten 9](../../images/runner-setup-9.png)

Bei Erfolg wird eine Meldung angezeigt:

![Verbindung einrichten 10](../../images/runner-setup-10.png)

Nachdem alle Einstellungen eingegeben und geprüft wurden, müssen Sie **Speichern** drücken:

![Verbindung einrichten 11](../../images/runner-setup-11.png)

Im Ordner Data wird eine Datei **connector.json** erstellt (falls sie nicht bereits vorhanden war), die die gespeicherten Einstellungen enthält.

Um die Integration mit [Telegram](../telegram_services.md) einzurichten, wählen Sie den Menüpunkt:

![Verbindung einrichten 1 (2)](../../images/runner-telegram-1.png)

Und authentifizieren Sie sich mit einer geeigneten Methode:

![Verbindung einrichten 2 (2)](../../images/runner-telegram-2.png)

Für die Authentifizierung per Token geben Sie das Token von [https://stocksharp.com/de/profile/](https://stocksharp.com/de/profile/) ein:

![Profil](../../images/stocksharp-account-profile.png)

Bei Erfolg zeigt das Programm die verfügbaren Telegram-Optionen an:

![Verbindung einrichten 3 (2)](../../images/runner-telegram-3.png)
