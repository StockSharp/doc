> [!CAUTION]
> **Der Dienst GDAX ist nicht mehr verfügbar. Auch sein Nachfolger Coinbase Pro wurde eingestellt; für Coinbase sollte der aktuelle Coinbase-Konnektor verwendet werden. Dieser Konnektor funktioniert nicht; die Dokumentation dient nur noch als Referenz.**

# Grafische Konfiguration GDAX

Für alle [S#](../../../../api.md)-Produkte erfolgt die grafische Konfiguration der Verbindung im [Fenster für Verbindungseinstellungen](../../../graphical_user_interface/connection_settings_window.md):

![API-GUI-Einstellungen GDAX](../../../../../images/api-connector-gdax-settings.png)

- **Schlüssel** - Schlüssel.
- **Geheimnis** - Geheimer Schlüssel.
- **Kennphrase** - Kennphrase.
- **Saldo** - Intervall für die Saldenprüfung. Erforderlich bei Ein- und Auszahlungen.
- **Verbindungsprüfung** - Intervall für die Serverprüfung, um zu verfolgen, ob die Verbindung aktiv ist. Standardmäßig 1 Minute.
- **Einstellungen für die Wiederverbindung** - Mechanismus zur Überwachung der Verbindung mit den Einstellungen des Handelssystems. ([Einstellungen für die erneute Verbindung](../../reconnection_settings.md))

## Empfohlene Inhalte

[Konnektoren](../../../connectors.md)

[Grafische Konfiguration](../../graphical_configuration.md)

[Eigenen Connector erstellen](../../creating_own_connector.md)

[Einstellungen speichern und laden](../../save_and_load_settings.md)
