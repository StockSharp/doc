# Logs

The **Logs** tab shows everything the application reports about its work: messages of the connection, strategies, emulation and the shell itself.

![Shell log tab with records](../../../images/shell-log-00.png)

Each record is the time, the level (debug, info, warning, error), the source and the text. Strategy records are marked with the strategy identifier, so when several strategies are running at the same time, you can see whose message it is.

Above the table, the number of accumulated errors and warnings is shown, along with a button that clears the log. The table itself can filter records by level, search by text, select columns and export its contents.

The logs are the first place to look if a strategy does not start, does not place orders, or a run on history ends right after it begins.

## How to find the cause of a missed reversal

Open the log after [the test with volume limit](emulation.md). In the orders table, the status is shown as **Error**, yet the error counter in the log is zero. The risk rule trigger is recorded as a warning.

1. Expand **Common → Strategies** and select the desired robot. Find the first warning. In the adjacent messages, you can see when trading is blocked and when the restriction is lifted.

![Strategy messages when the risk rule triggers](../../../images/shell-risk-log-00.png)

2. In the search field, enter `StopTrading`. If the lines disappear, check whether **Warnings** are enabled. The search takes into account the selected levels and source.

![Filtering warnings by action name](../../../images/shell-log-search-00.png)

3. Go back to the source **Common**, enable **Messages**, and replace the query with `Started`. Find the source and the time of transition to the working state. The same text appears when exiting this state. Read both parts of the line with the arrow.

![Searching the log for simulator state changes](../../../images/shell-log-start-00.png)

Clear the search bar before the next startup. If you want to see new messages as they arrive, enable **Auto scroll**.

To investigate the rejection, open **Own trades**. In the reference run the strategy sold one unit on March 2 at 06:45 UTC. The next buy of two units should have reversed the position on March 3 at 06:30 UTC. When the volume rule triggers, that buy is missing. Look for a strategy warning at that timestamp. On a separate copy in emulation, remove the rule under test and repeat the run without changing anything else. Check that the buy reappears.

## See also

[Common](common.md)
