# OSL

Der Konnektor **OSL** verbindet sich mit dem Spotmarkt von OSL Hong Kong ProTrade. Wählen Sie `BTCUSD@OSL` oder `BTCHKD@OSL`, um öffentliche Daten ohne API-Schlüssel abzurufen.

Per WebSocket erhalten Sie Kurse, Abschlüsse und Orderbuchdaten mit bis zu 15 Preisstufen je Seite. Der Konnektor nutzt REST für Instrumente, Kerzen sowie das Erteilen und Stornieren von Aufträgen. Änderungen am Guthaben, Auftragsstatus und Ausführungen werden per WebSocket übermittelt.

OSL gewährt gewöhnlichen Privatkunden keinen Zugang zur Handels-API. Für Kontofunktionen benötigen Sie Zugangsdaten von OSL Hong Kong. Limit- und Marktaufträge erfordern die Berechtigung `SPOT_TRADE`. Geben Sie die Menge in Einheiten des Basiswerts an.

## Siehe auch

[Konnektoren](../../connectors.md)

[Grafische Konfiguration](../graphical_configuration.md)

[Einstellungen speichern und laden](../save_and_load_settings.md)

[Erstellen eines eigenen Connectors](../creating_own_connector.md)

[Aufträge](../../orders_management.md)

[Neuen Auftrag erstellen](../../orders_management/create_new_order.md)
