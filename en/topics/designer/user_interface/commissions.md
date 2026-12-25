# Commissions

In the [Backtesting settings](components/backtesting_settings.md) panel, you can set the commission monitoring settings.

In the **Commissions** window, you should select the type of commission, set the commission value and the condition under which the commission will be charged.

![Designer Commission Rule](../../../images/designer-commission-rule.png)

### List of commission types

List of commission types

- **Orders (number)** – the commission for the number of orders.
- **Order** – the commission for the order.
- **Order (volume)** – the commission for the volume in the order.
- **Trade (number)** – the commission for the number of trades.
- **Trade (price)** – the commission for the trade price.
- **Trade** – the commission for the trade.
- **Trade (volume)** – the commission for the volume in the order.
- **Security** – the instrument commission.
- **Security (type)** – the instrument type commission.
- **Turnover** – the commission for turnover.
- **Board** – the board commission.

## Per trade or per volume unit

In advanced emulator settings, open **Commission**. Perform three backtests with a single buy order of volume 3. First, remove commissions, then select **Trade**, then replace this rule with **Trade (volume)**. Set both rules to an absolute rate of 2 and a minimum of 0.

| Rule | Commission | Net result at 2.94 P/L |
|---|---:|---:|
| No | 0 | 2.94 |
| Per trade | 2 | 0.94 |
| Per unit | 6 | -3.06 |

In this example, the position remains open. If the result differs, check whether both rules are active simultaneously, and compare the number of fills.

![Selecting the simulator commission rule](../../../images/designer-trade-fee.png)
