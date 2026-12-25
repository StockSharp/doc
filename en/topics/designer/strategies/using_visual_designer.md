# Using Blocks

## How to build the first branch

Find **Candles** in the palette and move the block to the canvas. Add an **Indicator**, select its type and period. Connect the output of the candle to the input of the indicator. Hover over each connector and match the types. For verification, it is not necessary to connect trading commands.

![Candle output and indicator input on the canvas](../../../images/designer-palette-connection.png)

Using blocks does not require programming skills. The process of creating a strategy involves combining blocks and connections (lines), visually representing the entire workflow.

You can add a new strategy by pressing the **Add** ![Designer Panel Circuits 01](../../../images/designer-panel-circuits-01-button.png) button in the **Common** tab and choosing **Strategy**. Or, by right-clicking on the **Backtest** folder in the **Scheme** panel, and pressing the **Add** ![Designer Panel Circuits 01](../../../images/designer-panel-circuits-01-button.png) button in the dropdown menu:

![Designer The creation of a strategy 00](../../../images/designer-creation-of-strategy-00.png)

After pressing the **Add** ![Designer Panel Circuits 01](../../../images/designer-panel-circuits-01-button.png) button, a window will appear with a choice of content type to create the strategy on:

![Designer The creation of a strategy 02](../../../images/designer-creation-of-strategy-02.png)

To create a strategy out of blocks, you need to select the **Scheme** tab. You can also choose a template that will be used as the initial scheme.

After pressing **OK**, a new strategy will appear in the **Backtest** folder of the **Scheme** panel. A new tab with the strategy will appear in the workspace, and upon navigating to it, the **Backtest** tab will automatically open in the ribbon. On the **Scheme** panel, right-clicking on the strategy opens a menu that allows you to rename the strategy, among other actions.

![Designer The creation of a strategy 01](../../../images/designer-creation-of-strategy-01.png)

The strategy tab consists of the **Scheme** panel ([Strategy Designer](using_visual_designer/diagram_panel.md)), as well as other tabs that represent the [graphical components](../user_interface/components.md) of the strategy, necessary for displaying the results of testing the strategy created in the **Scheme** area. Detailed information about strategy testing is described in the section [Example of backtesting](../backtesting/getting_started.md).

## Connect two indicators to one data source

On a new sheet, add **Candles** and two instances of **Indicator**. For each, select SMA. Set the periods to 10 and 80 respectively. Draw a separate connection from one candle's output to the input of each indicator. The second moving average should be calculated on the same candle, so do not connect the input of the second SMA to the output of the first candle.

![Separate connections from m5 to SMA 10 and SMA 80](../../../images/designer-sma-shared-candle.png)

Select the two indicators one by one and verify the periods in their properties. Check [candle transmission step by step](../backtesting/debugging/step_by_step_execution.md). When the indicators have free outputs, this diagram verifies the calculations and does not place orders.

## See Also

[Strategy Designer](using_visual_designer/diagram_panel.md)
