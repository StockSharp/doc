# Matching instruments-connections

The same instrument in different trading systems can be called differently. It is possible to match the instrument and the connections via which this instrument will be traded, and specify how it is identified in the external trading system.

This allows you to organize the received data and simplify storage. Actually, all incoming data from various sources will be consolidated in one place and not by the source name, but by the instrument name.

This is also useful when trading the same instrument on different trading boards or via different connections (or brokers). Also, it allows getting data from one connection and making trades via another connection.

To match instruments and connections you need:

1. Open **Securities** on the toolbar. In the Securities panel, click **Mappings**.

   ![Mappings in the Securities panel](../../../images/hydra-security-mappings-open.png)

2. Select the adapter from the list, such as **ByBit**.

   ![Adapter selector for instrument mappings](../../../images/hydra-security-mappings-selector.png)

3. Click **+**. Enter the StockSharp identifier in **Security code** and **Board Code**. Enter the identifier for the selected connection in **Adapter code** and **Adapter board code**. The example maps `BTC-USD@CRYPTO` to `BTCUSDT@BBITLIN` on ByBit.
4. Click **Save**. Repeat for every other connection that needs a mapping.

   ![Completed instrument mapping for ByBit](../../../images/hydra-security-mappings-example.png)

For **Hydra server** mappings, open **Market Data** → **Securities and connections**.

![Instrument mappings for the Hydra server](../../../images/designer-security-mapping-01-00.png)
