# Create instrument

Clicking the **Create security** ![Designer Creation tool 00](../../../images/designer-creation-tool-00.png) button opens the **Editing** window. To create a security, you should fill the security properties and click the **OK** button:

![Designer Creation tool 01](../../../images/designer-creation-tool-01.png)

Securities from different sources have unified identifiers. This is done so that the trading robot code does not depend on the connection type ([Connectors](../../api/connectors.md)). The following syntax is used for the security identifier - **\[security code\]@\[board code\]**. For example, for Apple shares on the NASDAQ stock exchange the identifier will be **AAPL@NASDAQ**.

Before creating a card, open the history directory and verify the full identifier. For example, for Sber shares, the code `SBER` and the same trading venue as in the local archive are required. The same short code on different trading venues results in different instruments. After saving, locate the entry in the strategy's instrument selection window. Verify the code and trading venue in separate columns.

## Recommended content

[Edit instrument](edit_instrument.md)
