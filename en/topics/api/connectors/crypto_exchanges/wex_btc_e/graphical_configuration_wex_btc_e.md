> [!CAUTION]
> **The BTC-e and WEX exchanges have ceased operations. The connector no longer works; the documentation is retained for reference only.**

# Graphical configuration WEX (BTC-e)

For all [S#](../../../../api.md) products, graphical configuration of the connection is performed in the [Connection settings window](../../../graphical_user_interface/connection_settings_window.md):

![API GUI Settings WEX (BTC-e)](../../../../../images/api-connector-wex-settings.png)

- **Key** - Key.
- **Secret** - Secret.
- **Domain (address)** - Domain address.
- **Balance** - Balance check interval. Required in case of deposit and withdrawal actions.
- **Heart beat** - Server check interval to track that the connection is alive. By default equal to 1 minute.
- **Reconnection settings** - Mechanism for tracking connections with the trading system settings. ([Reconnection settings](../../reconnection_settings.md))

## Recommended content

[Connectors](../../../connectors.md)

[Graphical configuration](../../graphical_configuration.md)

[Creating own connector](../../creating_own_connector.md)

[Save and load settings](../../save_and_load_settings.md)
