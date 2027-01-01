# Graphical Configuration of OSL

For all [S#](../../../../api.md) products, graphical configuration of the connection is performed in the [Connection Settings Window](../../../graphical_user_interface/connection_settings_window.md).

Select **OSL** in the connection settings and connect. Find `BTCUSD@OSL` and open its order book.

Leave both credential fields blank for public data. Loading an OSL Global profile preserves its ID and leaves the credentials blank.

- `Key` - API key.
- `Secret` - API secret.
- `IsProfessional` (PI) - By default, the connector lists active pairs marked `retailAvailable`. Enable `PI` for a professional investor account to list pairs marked `piAvailable`. This setting grants no trading permissions.

## See also

[Connectors](../../../connectors.md)

[Graphical Configuration](../../graphical_configuration.md)

[Creating Your Own Connector](../../creating_own_connector.md)

[Save and Load Settings](../../save_and_load_settings.md)
