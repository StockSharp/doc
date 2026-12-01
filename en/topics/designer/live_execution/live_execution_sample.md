# Running a strategy on Binance Futures Demo

The **Sample candles** diagram plots five-minute BTCUSDT candles from Binance Futures Demo. Use it to check the connection, start the strategy, explore its chart, and stop it.

1. In [Connection settings](../connections_settings.md), add [Binance](../../api/connectors/crypto_exchanges/binance.md). Enable demo mode, select the Futures section, provide the API key and secret for your demo account, and connect.
2. In the **Backtest** folder, right-click **Sample candles** and select **Live**. Designer opens the trading copy in a new tab.

   ![Live command in the Sample candles context menu](../../../images/designer_example_of_live_trading_00.png)

3. On the **Live** ribbon tab, select the demo account in **Portfolio** and BTCUSDT in **Security**.

   ![Live ribbon with BTCUSDT selected and the Start button](../../../images/designer_example_of_live_trading_01.png)

4. Click **Start** and open **Chart**. Designer loads five-minute BTCUSDT candles from the venue.

   ![Five-minute BTCUSDT candles on the strategy chart](../../../images/designer_example_of_live_trading_02.png)

5. Roll the mouse wheel over the chart to zoom in on part of the history.

   ![Zoomed chart of the running strategy](../../../images/designer_example_of_live_trading_03.png)

6. Click **Stop**. Once the strategy stops, **Start** becomes available again.

   ![Sample candles after stopping](../../../images/designer_example_of_live_trading_04.png)

## See also

[Live trading interface](user_interface.md)
