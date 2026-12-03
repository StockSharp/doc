> [!CAUTION]
> **The GDAX service is no longer available. Its successor, Coinbase Pro, has also been discontinued; use the current Coinbase connector for Coinbase. This connector does not work; the documentation is retained for reference only.**

# Graphical configuration GDAX

For all [S#](../../../../api.md) products, graphical configuration of the connection is performed on the [Connection settings window](../../../graphical_user_interface/connection_settings_window.md):

![API GUI Settings GDAX](../../../../../images/api-connector-gdax-settings.png)

- **Key** - Key.
- **Secret** - Secret.
- **Passphrase** - Passphrase.
- **Balance** - Balance check interval. Required in case of deposit and withdraw actions.
- **Heart beat** - Server check interval for tracking that the connection is alive. By default, equal to 1 minute.
- **Reconnection settings** - Mechanism for tracking connections with the trading system settings. ([Reconnection settings](../../reconnection_settings.md))

## Recommended content

[Connectors](../../../connectors.md)

[Graphical configuration](../../graphical_configuration.md)

[Creating own connector](../../creating_own_connector.md)

[Save and load settings](../../save_and_load_settings.md)
