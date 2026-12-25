# First strategy

To create schemas of strategies and composite elements, and to test the obtained strategies on historical data, you can use an example of the strategy of moving average (SMA). It allows you to go through a complete cycle from creating a strategy to its testing and debugging. The strategy of moving average (SMA) can be found in the **Backtest** folder of the **Schemas** panel.

1. Creating a new strategy from the cubes as described in [Using Code](../using_code.md). To add a new strategy by click the **Add** ![Designer Panel Circuits 01](../../../../images/designer-panel-circuits-01.png) button in the **Common** tab and selecting **Strategy**. Or by right-click the **Backtest** folder in the **Schemas** panel, and to click the **Add** ![Designer Panel Circuits 01](../../../../images/designer-panel-circuits-01.png) button in the drop-down menu.

![Designer The creation of a strategy 00](../../../../images/designer-creation-of-strategy-00.png)

After clicking the **Add** ![Designer Panel Circuits 01](../../../../images/designer-panel-circuits-01.png) button in the **Backtest** folder of the **Schemas** panel, a new strategy will appear. In the workspace, a new tab with a strategy appears, when you switch to it, the **Backtest** tab will automatically open in the ribbon. The strategy name is changed with the **Rename** item of the context menu of the **Schemas** panel, and a brief description is entered right in the **Description** column of this panel.

![Designer The creation of a strategy 01](../../../../images/designer-creation-of-strategy-01.png)

2. In the **Schema** tab, open **Palette** and **Element parameters**. If a panel is collapsed to an edge, click its side tab and then the pin in the panel header to keep it open.

   ![Pins in the diagram panels](../../../../images/designer-algorithm-creation-of-elements-13.png)

![Designer Algorithm creation of cubes 00](../../../../images/designer-algorithm-creation-of-elements-00.png)

3. The essence of the strategy of moving average (SMA) is as follows:

- There are two moving averages with different calculation periods, a long SMA and a short SMA. In the example, the [Indicator](elements/common/indicator.md) cube of the long SMA is called Long SMA with a period of 80 candles, a short SMA is called Short SMA with a period of 10 candles.
- When a short moving average crosses a long one bottom-up, open a long position.
- When a short moving average crosses a long one top-down, open a short position.
- If there is an opposite position at the moment of receiving a signal to open a position, turn around the position.

4. For all strategies, you need an instrument and a portfolio, which will be used for trades. You should add them from the **Palette** panel to the **Designer** panel. In the example, the [Variable](elements/data_sources/variable.md) cube with the **Instrument** type is called the Instrument, the [Variable](elements/data_sources/variable.md) cube with the **Portfolio** type is called the Portfolio. The Instrument and Portfolio cubes have the **Parameters** check box selected by default — it is located in the advanced settings of the cube (the **Advanced settings** link on the **Element parameters** panel). When the check box is selected, the cube will take value from the strategy settings. If you do not select the check box, you should manually enter the instrument and portfolio values. If you leave the Value field of the [Variable](elements/data_sources/variable.md) cube empty and do not set check box of parameters, the strategy during testing will give an error out about the unset value of the [Variable](elements/data_sources/variable.md) cube.

![Designer Algorithm creation of cubes 01](../../../../images/designer-algorithm-creation-of-elements-01.png)

If you need to use several instruments or portfolios in the strategy, then for each cube you should uncheck the **Parameters** box and set the value of the instrument or portfolio.

![Designer Algorithm creation of cubes 02](../../../../images/designer-algorithm-creation-of-elements-02.png)

![Designer Algorithm creation of cubes 03](../../../../images/designer-algorithm-creation-of-elements-03.png)

5. After adding the instrument and portfolio, you should add two [Indicator](elements/common/indicator.md) cubes, select the SMA type, name the first Long SMA, set the period of 80 candles, name the second Short SMA, set the period of 10 candles.

![Designer Algorithm creation of cubes 04](../../../../images/designer-algorithm-creation-of-elements-04.png)

6. For the indicators to work, pass a candle series to them. To do this, create the [Candles](elements/data_sources/candles.md) cube. In the example, only formed candles with a timeframe of 5 minutes are used.

![Designer Algorithm creation of cubes 05](../../../../images/designer-algorithm-creation-of-elements-05.png)

7. After adding the indicators, you need to add two cubes that define the intersections of the indicators. These are the [Crossing](elements/common/crossing.md) cubes from the composite elements. The first cube is called Crossing Up. It defines the intersection from bottom to top. The Short SMA indicator is passed to the upper input of the cube, and the Long SMA indicator to the lower input. The CurrComparison operator is set to a value larger, the PrevComparison operator is set to less than or equal to. The second cube is called Crossing Down, it defines the intersection from top to bottom. The Short SMA indicator is passed to the upper input of the cube, and the Long SMA indicator to the lower input. The CurrComparison operator is set to a value less, the PrevComparison operator is set to greater than or equal to.

![Designer Algorithm creation of cubes 06](../../../../images/designer-algorithm-creation-of-elements-06.png)

8. Add the [Chart](elements/common/chart.md) to display candles, indicators, and trades visually. Add display elements for candles, two indicators, and trades to the [Chart](elements/common/chart.md).

![Designer Algorithm creation of cubes 07](../../../../images/designer-algorithm-creation-of-elements-07.png)

9. As a source of trades for display on the chart the **Trades** cube of the strategy is used. The example is called Strategy trades.

![Designer Algorithm creation of cubes 08](../../../../images/designer-algorithm-creation-of-elements-08.png)

10. To open a position, add two [Register order](elements/orders/register.md) cubes. The first cube is for the purchase by a market order. The following are passed to the input of this cube: the **Instrument**, the signal for opening a position from the Crossing Up intersection cube, the **Portfolio** and the volume of the order. The second cube is for sale by a market order. The following are passed to the input of this cube: the **Instrument**, the signal for opening a position from the Crossing Down intersection cube, the **Portfolio** and the volume of the order.

![Designer Algorithm creation of cubes 09](../../../../images/designer-algorithm-creation-of-elements-09.png)

11. By connecting the above elements with lines ([Lines](lines.md)), a schema is obtained without taking into account the current position of the strategy. In such condition, it will gain an excessive amount of lots.

![Designer Algorithm creation of cubes 10](../../../../images/designer-algorithm-creation-of-elements-10.png)

To control the position, you need to add the [Position](elements/positions/current.md), cube to the input of which **Instrument** and **Portfolio** are passed.

![Designer Algorithm creation of cubes 11](../../../../images/designer-algorithm-creation-of-elements-11.png)

To process the current position, you can use the ready-made schema described in [Get current position](schema_samples/get_current_position.md). This schema determines the actual value of the required order volume. If the position must be reversed, it returns twice the portfolio value.

12. As a result, the completed strategy looks like:

![Designer Algorithm creation of cubes 12](../../../../images/designer-algorithm-creation-of-elements-12.png)

## Close or reverse a position with one signal

Leave the signal source unchanged and perform two backtests with a zero initial position. Open a long position of one unit. When the next reverse signal occurs, compare the two conditions of the block [Modify Position](elements/positions/modify.md).

| Condition | Sales volume | New position |
|---|---:|---:|
| Close | 1 | 0 |
| Reverse | 2 | −1 |

When reversing from +2 to -2, the volume of sales equals 4. To verify, take the actually filled position. Before re-entering, check [active orders](elements/positions/current.md).

![Position change condition in the order settings](../../../../images/designer-exit-condition.png)

## Recommended content

[Composite elements](composite_elements.md)
