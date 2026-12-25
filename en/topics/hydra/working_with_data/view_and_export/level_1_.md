# Level 1 

In the window that appears, select the securities, the required time interval and click the ![hydra find](../../../../images/hydra-find.png) button:

![hydra export level1](../../../../images/hydra-export-level-1.png)

The **Fields** list sets which Level 1 values are shown in the table and included in the export. Mark the required fields in the drop-down list; the search line at the top of the list leaves only the fields whose name contains the typed text:

![hydra export security change selected](../../../../images/hydra-export-security-change-selected.png)

The received values can be [exported to the required format](../export_data.md).

If some fields are empty, compare consecutive messages. In one line, only the best bid may update, and after several seconds, only the best ask may update. An empty update field does not mean zero price. Leave the price, volume, and time for each side to be verified.
