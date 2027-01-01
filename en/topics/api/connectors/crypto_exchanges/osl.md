# OSL

The **OSL** connector connects to the OSL Hong Kong ProTrade spot market. To view public data without API keys, select `BTCUSD@OSL` or `BTCHKD@OSL`.

WebSocket delivers quotes, trades and order book snapshots with up to 15 levels per side. The connector uses REST for instruments, candles, order placement and cancellation. Balance changes, order updates and fills arrive over WebSocket.

OSL does not grant trading API access to general retail clients. Account operations require credentials from OSL Hong Kong. Limit and market orders require `SPOT_TRADE`. Enter the quantity in units of the base asset.

## See also

[Connectors](../../connectors.md)

[Graphical Configuration](../graphical_configuration.md)

[Save and Load Settings](../save_and_load_settings.md)

[Creating Your Own Connector](../creating_own_connector.md)

[Orders](../../orders_management.md)

[Create New Order](../../orders_management/create_new_order.md)
