# Buy\/Sell

The **Buy\/Sell** component is a group of tickets. Each ticket shows the best prices of one instrument and places orders on it for the selected portfolio. A ticket is added with the ![Designer Creation tool 00](../../../../images/designer-creation-tool-00.png) button; at the first connection, the panel creates tickets for the first instruments of the venue by itself.

![Terminal Buy Sell 00](../../../../images/terminal-buy-sell-00.png)

## Ticket settings

The gear button under a ticket opens its settings: **Security**, **Portfolio**, **Working volume**, the order book **Depth**, and which blocks the ticket shows:

- **Limit orders** — the **Buy** and **Sell** buttons with a price field between them; the buttons next to the field put the best bid or ask price into it;
- **Market Orders** — **Buy**, **Sell**, **Close position** and **Reverse position** at market;
- **Cancel all** — a button that cancels all orders for the instrument of the ticket.

![Terminal ticket settings](../../../../images/terminal-buy-sell-01.png)

The instrument of the ticket can be changed by dragging a row from [Instruments](instruments.md) onto the ticket; if you drag a row from [Positions](positions.md), the ticket takes its instrument and portfolio.

## Hotkeys

The ticket of the **Buy\/Sell** panel of the [workspace](../workspace.md) that is open now responds to keys: **F9** — buy at market, **F10** — sell at market, **Esc** — cancel all orders. While the cursor is in an input field, the keys do not work.

> [!WARNING]
> **F9** and **F10** send real market orders to the venue without confirmation.

## Two tickets and input focus

Click **+** to open a second instrument. Each order ticket has its own instrument, portfolio and quantity. After editing a price, check where the cursor is. Inside the input field, **Esc** ends editing. Outside it, the same key can cancel orders. Test shortcuts only in a demo profile.

## Close or reverse a position

In the demo, buying 0.0045 and selling 0.0015 leaves a long position of 0.003. The order quantity field still shows 0.0015. In one-way mode, the green reverse button creates a sell order for 0.006. A full fill leaves a position of −0.003. The red close button then creates a buy order for 0.003.

The team calculates the volume by position. Wait for a response to the first command and check [fills](trades.md) and [position](positions.md) until the next click.

## Recommended content

[Order book](order_book.md)

[Level 2](level_2.md)

[Main menu](../ribbon.md)
