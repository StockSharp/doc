# OSL-Connector-Einstellungen

Lassen Sie für öffentliche Daten beide Schlüsselfelder leer. Beim Laden eines Profils von OSL Global bleibt die Profil-ID erhalten. Die bisherigen Schlüssel werden nicht übernommen.

## Verbindungsparameter

- `Key` - API-Schlüssel.
- `Secret` - Geheimer API-Schlüssel.
- `IsProfessional` (PI) - Standardmäßig zeigt der Konnektor aktive Paare mit der Kennzeichnung `retailAvailable` an. Aktivieren Sie `PI` für ein Konto eines professionellen Anlegers, um Paare mit `piAvailable` anzuzeigen. Diese Einstellung erteilt keine Handelsberechtigung.

OSL gewährt gewöhnlichen Privatkunden keinen Zugang zur Handels-API. Für Kontofunktionen benötigen Sie Zugangsdaten von OSL Hong Kong. Limit- und Marktaufträge erfordern die Berechtigung `SPOT_TRADE`. Geben Sie die Menge in Einheiten des Basiswerts an.

## Offizielle API-Dokumentation

- [API-Zugang](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [Echtzeitdaten (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
