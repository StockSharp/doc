# Connections settings

## Test the connection on a demo account

To test a connection, open the **Common** tab, click the arrow next to **Connect** and choose **Connection settings**. Add **Binance**, enable **Demo** and select only **Futures**. Opening the demo account link and enabling demo mode are separate actions. A historical data source cannot test a trading connection.

Click **Verify** when the fields are empty. Below the form, missing parameter names will appear. Enter the key and secret specifically for the demo environment and verify again. Save the parameters and click **Connect** separately. Check the status at the bottom of the window and the appearance of the **Disconnect** command. Running the strategy to verify the connection is not required.

![Binance futures market selected in Designer](../../images/designer-demo-sections.png)

1. When clicking the arrow next to the **Connect** ![Designer The quick access toolbar 00](../../images/designer-quick-access-toolbar-00.png) button, the **Connection settings** button appears:

![Designer The connection settings 00](../../images/designer-connection-settings-00.png)

2. When clicking the **Connection settings** button, the **Connection settings** window opens which is divided into 3 areas:

![Designer The connection settings 01](../../images/designer-connection-settings-01.png)

3. Clicking the ![Designer The connection settings 02](../../images/designer-connection-settings-02.png) button activates the drop-down list of supported connectors. The selected connectors are displayed in the area No. 1. The ![Designer The connection settings 03](../../images/designer-connection-settings-03.png) button removes the selected connector. In the first column of area 1, select the connectors to start when you click **Connect** ![Designer The connection settings 04](../../images/designer-connection-settings-04.png).

The **Market data** and **Trades** fields display whether the connector supports market data and work with orders.

4. When the **Auto-connect** check box is selected, the connection automatically connects when [Designer](../designer.md) starts.

5. Area 2 shows the settings for the selected connector. See [Connector settings](connections_settings/connectors_settings.md) for the available options.

  > [!IMPORTANT]
  > **Advanced settings** are needed in special cases, and changing them is not recommended.

6. Click **Verify** to test the selected connector. The result appears at the bottom of the connection settings window.

![Designer The connection settings 10](../../images/designer-connection-settings-10.png)

7. Area 3 lists the types of messages the connector can receive or send. Select the checkboxes for the message types you need.

![Designer The connection settings 11](../../images/designer-connection-settings-11.png)

8. Clicking the **Network settings** button will open the **Proxy-server settings** window:

![Designer The connection settings 13](../../images/designer-connection-settings-13.png)

## Recommended content

[Strategies dashboard](live_execution/strategies_dashboard.md)
