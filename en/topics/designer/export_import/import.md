# Import

The Designer allows you to import any type of data: strategies, blocks, and indicators. There are several ways to import:

- In the **Schemes** panel, right-click on the strategy folder, and in the menu that appears, select **Import**.
- On the **Common** tab, press the **Import** button, and in the menu that appears, select **Strategy**, **Own element**, or **Indicator**:

![Designer Import strategies 00](../../../images/designer-import-strategies-00.png)

When names match, Designer will suggest selecting an action.

![Designer Import strategies 01](../../../images/designer-import-strategies-01.png)

## Re-importing the same diagram

To preserve both options, select **Add**. In the newly available field, specify a different name and confirm the import. Use **Override** when you need to replace an existing option.

Check the **Schemas** tree. For example, after re-importing an independent schema with one custom block, two strategies and one common block appeared. Take this into account before editing its source code.

Open both diagrams and check the connection to the block’s input. Set a breakpoint on its output and run a backtest. If the strategy loads without producing any values, check the instrument, date range and path to historical data.
