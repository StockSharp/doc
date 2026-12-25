# Common

The **Common** tab shows what has come from the connection: portfolios, positions, orders, own trades and securities.

![Shell Common 00](../../../images/shell-common-00.png)

The area is made of separate panels. Any of them can be dragged by its header to another place, the area can be split vertically or horizontally, and a panel can be undocked into a separate window and docked back. The layout is saved with the **Save layout...** button on the command bar and restored at the next start.

| Panel | What it shows |
|---|---|
| **Positions** | portfolios and positions by them |
| **Orders** | orders and registration failures |
| **Own trades** | own trades |
| **Securities** | selected instruments and their quotes |

While there is no connection, the panels are empty, and the status bar at the bottom of the window shows a hint that you need to connect.

On the right of the command bar, the number of securities, portfolios, orders and trades currently in the area is shown.

## Monitor two futures contracts

After [connecting to Binance Futures Demo](../connections_settings.md) the instrument directory already contains available contracts. The observation list may be empty at this time.

1. Open **Securities** and click **+**. In the field above the table labeled **In storage**, enter `BTCUSDT`.
2. Select the row with the exact code `BTCUSDT` and trading venue `BNBFT`. In the list, there may be contracts with a date in the name. Use the right arrow to move the selected futures into the **Enabled** list.
3. Replace the search query with `ETHUSDT`, add a second contract, and click **OK**. Both rows should remain in the table.

![Two futures contracts in the selection list](../../../images/shell-watch-pair-00.png)

After receiving quotes, compare the prices of the most recent trades. Click on each row to view on the right the tick size, volume step, and minimum volume. Quotes may appear at different times.

![Two contract quotes and the selected ETHUSDT parameters](../../../images/shell-watch-prices-00.png)

To remove a contract, select it in the right list and click the left arrow. **Cancel** leaves the original set, **OK** saves the change.

## How to verify operations

Find the order in **Orders** and verify its number, status, and remaining quantity. For this order number in **Own trades**, you can locate one or several fills. In **Positions**, check the final quantity for the required portfolio and instrument. A price change in the **Securities** table does not necessarily mean that a trade has occurred on the account.

### Two trades in one millisecond

In the demo, the position before the sale was 0.003. A single order for 0.006 generated two fills at 06:52:39.565 UTC. The first filled 0.0012 at 47,200 and the second filled 0.0048 at 47,198.30. The two rows have different trade IDs and the same order ID.

Add up the fill quantities and check the position after each fill. The first leaves a position of 0.0018 and the second brings it to −0.003. Keeping just one row per timestamp gives incorrect volume and position totals. When checking the balance, include the commission on each fill.

## Recommended content

[Real-time](real_time.md)

[Logs](log.md)
