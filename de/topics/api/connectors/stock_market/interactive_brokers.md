# Interactive Brokers

**Interactive Brokers** - Handelsplattform für den Handel mit Finanzanlagen, darunter Aktien, Optionen, Futures, EFPs, Futures-Optionen, Forex, Anleihen und Fonds.

Bevor Sie Handelsroboter für diese Handelsplattform schreiben, lesen Sie die Links unter [Konnektoren](../../connectors.md).

## TWS-Konfiguration Interactive Brokers

[Konto eröffnen](https://stocksharp.com/s/fv5vDiv8/) · [Testzugang anfordern](https://stocksharp.com/s/qqB74WvL/)

1. Sie müssen Verbindungen von anderen Programmen erlauben (z. B. vom Handelsalgorithmus auf [S#](../../../api.md)). Öffnen Sie dazu das Einstellungsmenü "File -> Global configuration...". Wählen Sie im neuen Fenster "Configuration -> API -> Settings" aus:

   ![Interactive Brokers Einstellungen](../../../../images/interactive-brokers-settings.png)
2. Aktivieren Sie den Modus "Enable ActiveX and Socket Clients".
3. Fügen Sie außerdem die Adresse des Computers hinzu, auf dem der Algorithmus ausgeführt wird (lokale Adresse: 127.0.0.1). Dadurch muss die Berechtigung für die Terminalverbindung nicht bei jedem Start des Algorithmus erneut bestätigt werden.

## Siehe auch

[Konnektoren](../../connectors.md)

[Grafische Konfiguration](../graphical_configuration.md)

[Einstellungen speichern und laden](../save_and_load_settings.md)

[Eigenen Connector erstellen](../creating_own_connector.md)

[Auftragsverwaltung](../../orders_management.md)

[Neuen Auftrag erstellen](../../orders_management/create_new_order.md)

[Neue Stop-Order erstellen](../../orders_management/create_new_stop_order.md)

[Adapterinitialisierung Interactive Brokers](interactive_brokers/adapter_initialization_interactive_brokers.md)
