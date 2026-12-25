# Connection settings

Connection setup in Terminal includes choosing connectors and configuring their connection parameters. The shared Designer guide below explains how to use the connection settings window.

See 

[Connections settings](../designer/connections_settings.md)

## Connect to Binance Futures Demo

For the first connection, use a separate profile. Disable real accounts. In the settings, click **+**, add Binance, enable **Demo**, and leave only **Futures** in the sections. Mode and section are set independently.

![Only market data and instrument lookup enabled for demo futures](../../images/terminal-binance-demo-quotes.png)

Viewing prices requires market data and instrument lookup. To trade on the demo server, use the key and secret for the demo account. Enable order submission and cancellation, order status and portfolio lookup. Test the connection and wait for the demo portfolio to appear.

In [ticket](user_interface/components/buy_sell.md) verify the instrument with the trading venue code and the selected portfolio. Changing quotes confirm receipt of data. To verify access to the account, open the list of portfolios. To return to market viewing, disable trading operations in the connection settings after verifying orders and positions.
