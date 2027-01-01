# Grafische Konfiguration von OSL

Für alle [S#](../../../../api.md)-Produkte erfolgt die grafische Konfiguration der Verbindung im [Fenster für Verbindungseinstellungen](../../../graphical_user_interface/connection_settings_window.md).

Wählen Sie **OSL** in den Verbindungseinstellungen und stellen Sie die Verbindung her. Suchen Sie nach `BTCUSD@OSL` und öffnen Sie das Orderbuch.

Lassen Sie für öffentliche Daten beide Schlüsselfelder leer. Beim Laden eines Profils von OSL Global bleibt die Profil-ID erhalten. Die bisherigen Schlüssel werden nicht übernommen.

- `Key` - API-Schlüssel.
- `Secret` - Geheimer API-Schlüssel.
- `IsProfessional` (PI) - Standardmäßig zeigt der Konnektor aktive Paare mit der Kennzeichnung `retailAvailable` an. Aktivieren Sie `PI` für ein Konto eines professionellen Anlegers, um Paare mit `piAvailable` anzuzeigen. Diese Einstellung erteilt keine Handelsberechtigung.

## Siehe auch

[Konnektoren](../../../connectors.md)

[Grafische Konfiguration](../../graphical_configuration.md)

[Erstellen eines eigenen Connectors](../../creating_own_connector.md)

[Einstellungen speichern und laden](../../save_and_load_settings.md)
