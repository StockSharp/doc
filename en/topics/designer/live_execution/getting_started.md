# Add a strategy for live trading

To add a strategy to **Live trading**, in the [Schemas](../user_interface/schemas.md) panel right-click the required strategy from the **Backtest** folder and select ![Designer Live trade 00](../../../images/designer-live-trade-00.png) **Live**. The strategy will be added to the **Live** folder of the **Schemas** panel.

![Designer Live trade 01](../../../images/designer-live-trade-01.png)

Also, you can add a strategy to Live trade by clicking the ![Designer Live trade 00](../../../images/designer-live-trade-00.png) **Live** button on the **Backtest** tab.

![Designer Live trade 02](../../../images/designer-live-trade-02.png)

The Trade folder contains the strategies, added for running in Live-trade. The running strategies are marked with the ![Designer Panel Circuits 02](../../../images/designer-panel-circuits-02.png), sign, and the stopped strategies - with the ![Designer Panel Circuits 03](../../../images/designer-panel-circuits-03.png) sign.

## How to verify a copy before starting

Open a trading copy from the corresponding folder. Ensure that the original strategy remains in **Backtest**. For sample testing, use **Sample candles** and [demonstration connection](../connections_settings.md). The diagram has a source of candles and output to the chart, but no trading orders.

In the copy, choose an instrument and a demo portfolio for the same market segment. Check the properties for any instrument overrides left over from the test. Moving the copy into the **Live** group does not start it.

![Creating a trading copy from the backtest strategy menu](../../../images/designer-trading-copy.png)

## Recommended content

[User interface](user_interface.md)
