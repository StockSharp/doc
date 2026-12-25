# Position Protection

![Designer Protect positions 00](../../../../../../images/designer-protect-positions-00.png)

![Designer Protect positions 01](../../../../../../images/designer-protect-positions-01.png)

This block is used for automatically protecting open trades with stop-loss and take-profit.

### Incoming Sockets

- **Own trade** – the trade that needs to be protected with a stop-loss and take-profit.
- **Price** – the current price (can be taken from a candle, the last tick, etc.). Required for tracking the current price of the instrument and activating protective orders.

### Outgoing Sockets

- **Take-profit** – an order to lock in profits.
- **Stop-loss** – an order to limit losses.
- **Own transaction** – a transaction created by one of the above orders.

### Parameters

Take and Stop Parameters

- **Value** - the value of the take or stop.
- **Trailing** – is trailing protection used.
- **Timeout** - the timeout value after which protection is forcibly triggered at the market price.
- **Market orders** – use market orders (without price) for quick position closing.

![Designer Protect positions 02](../../../../../../images/designer-protect-positions-02.png)

> [!WARNING]
> Incoming transactions CANNOT be transactions of the entire strategy (the [Strategy Trades](../common/trades_by_strategy.md) block) as this will lead to incorrect calculation of the current position: the protection transactions will also become strategy transactions. The **Position Protection** block should receive transactions from the **Transaction** output socket of the [Order Registration](../orders/register.md) and [Modify Position](modify.md) cubes, or similar components that directly change the position.

## Test both outcomes

Submit a **Trade** from [registration of opening order](../orders/register.md) to the input **Trade**. Feed price updates from a selected source to the input **Price**. For a long position with a 0.50 offset, subtract it from the purchase price to obtain the stop-loss level.

Use two separate periods to trigger the profit target and the stop individually. Find the protective order first and then its fill. If the block receives only candle closes, it cannot detect a price touching the level within the candle.

![Stop loss and take profit for one entry](../../../../../../images/designer-position-guard.png)
