# Strategies dashboard

Clicking the **Panel** ![Designer Panel strategies 00](../../../images/designer-panel-strategies-00.png) button on the **Live** tab opens the **Live** panel.

![Designer Panel strategies 01](../../../images/designer-panel-strategies-01.png)

The **Live** panel is a table, displaying all strategies added to the **Live**. On the **Live** panel, you can view the current state of the strategy, and run or stop the strategy using the ![Designer Panel Circuits 02](../../../images/designer-panel-circuits-02.png), ![Designer Panel Circuits 03](../../../images/designer-panel-circuits-03.png) buttons.

Above the table there are the **Start all** and **Stop all** buttons, which start and stop all strategies of the table at once, and the **Settings** button of the selected strategy: it opens the window of its remote control settings, the same one that the settings button in the strategy row opens.

![Designer Panel strategies 02](../../../images/designer-panel-strategies-02.png)

- The first column is responsible for starting/stopping the strategy.
- The second column is for strategy settings.
- **Online** indicates whether all strategy indicators are formed and all subscriptions have transitioned to an **Online** [state](../../api/market_data/subscriptions.md).
- **Trading** allows you to change available operations. For example, prohibit opening new positions or increasing existing ones.
- **Position** shows the current position for the strategy's instrument. Clicking the cross button will close the position.
- The other columns display the current trading statistics of the strategy.

Double-clicking on a selected row will open the panel with the strategy.

## Check for duplicate starts

Connect to the demo environment and select the row **Sample candles**. Run only this instance. After the first chart update, stop it, wait for the state change, and restart it. Compare the time of the last candle, the area composition, and the number of runs. The second attempt should work without reopening the tab.

The **Start all** and **Stop all** commands apply to multiple rows. To check a single instance, use its individual actions. After completion, verify **Orders**, **Trades**, and **Positions**.

![Demo strategy running on the dashboard](../../../images/designer-demo-strategy.png)

## Recommended content

[Live execution sample](live_execution_sample.md)
