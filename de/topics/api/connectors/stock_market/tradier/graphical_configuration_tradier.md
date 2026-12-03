# Grafische Konfiguration von Tradier

Für alle StockSharp-Produkte erfolgt die grafische Verbindungseinrichtung im [Fenster für Verbindungseinstellungen](../../../graphical_user_interface/connection_settings_window.md):

![API-GUI-Einstellungen Tradier](../../../../../images/api-connector-tradier-settings.png)

- **Token** - Autorisierungstoken.
- **Demomodus** - Demomodus.

OAuth-Autorisierung:

1. Sie können das Token direkt in das Feld "Token" einfügen.
2. Wenn Sie das Token-Feld leer lassen und der Modus "Demo" nicht ausgewählt ist, wird die OAuth-Autorisierung verwendet.

OAuth-Autorisierungsprozess:

1. Wenn Sie auf die Schaltfläche "Prüfen" klicken, wird ein Fenster geöffnet:

   ![Grafische Konfiguration von Tradier Bildschirmfoto](../../../../../images/oauth-start.png)

2. Nach dem Klick auf "Starten" wird der Benutzer zur Tradier-Website weitergeleitet, um sich anzumelden:

   ![Tradier Anmeldung](../../../../../images/api-connector-tradier-settings-2.png)

3. Auf der Tradier-Website müssen Sie der StockSharp-Anwendung Zugriff auf Handelsoperationen erlauben:

   ![Tradier-Berechtigungen](../../../../../images/api-connector-tradier-settings-3.png)

4. Anschließend werden Sie zurück zur StockSharp-Website geleitet, und das Programm meldet sich automatisch an.

## Siehe auch

[Connectoren](../../../connectors.md)

[OAuth](../../oauth.md)

[Grafische Konfiguration](../../graphical_configuration.md)

[Eigenen Connector erstellen](../../creating_own_connector.md)

[Einstellungen speichern und laden](../../save_and_load_settings.md)
