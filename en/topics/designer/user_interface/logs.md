# Logs Panel

To simplify monitoring the operation of the program, there is a special **Logs** panel. This panel displays messages from all sources, strategies, and connections. In the **Logs** panel, the nesting of sources is shown as a tree. Each parent node contains messages of all nested sources and so on, down to the lowest level. For strategies, this hierarchy allows you to see child strategies. To open the **Logs** panel, you need to press the **Logs** button in the **Common** tab.

![Designer Panel Logs 01](../../../images/designer-panel-logs-01.png)

## How to find the cause of a failed startup

Remember the start time. In the log tree, select a specific strategy and enable errors. Find the first message after startup. For example, if the date order is incorrect, adjust the start and end of the period, then rerun the calculation. The previous record remains in the log, so verify the time of the new attempt. An empty trades table does not indicate an error by itself.

![Error in the selected strategy log](../../../images/designer-strategy-log.png)

## See Also

[Portfolios](portfolios.md)
