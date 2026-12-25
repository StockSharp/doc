# Risk Management

Open a strategy and select **Risks** on the [**Backtest**](components/backtesting_settings.md) or [**Live**](components/live_settings.md) tab. Stop the strategy before editing its rules. **OK** saves the rules with the configuration. **Cancel** discards the edits.

In the Risks window, it's necessary to select a **Risk Rule**, configure the triggering condition for the **Risk Rule**, and the action (Close positions, Stop trading, Cancel orders) that will be executed when the condition for the **Risk Rule** occurs.

You can configure several rules of the same type with different actions. The strategy takes the action of the first matching rule in the saved list for each message it checks. In the example below, an order volume of at least 20 triggers the first rule, which cancels orders.

![Designer Risk Rule](../../../images/designer-risk-rule.png)

### List of Risk Rules

List of Risk Rules

- **P/L** - a risk rule that monitors the size of profit/loss.
- **Position** - a risk rule that monitors the size of the position.
- **Position (Time)** - a risk rule that monitors the lifespan of a position.
- **Commission** - a risk rule that monitors the size of the commission.
- **Slippage** - a risk rule that monitors the amount of slippage.
- **Order Price** - a risk rule that monitors the price of an order.
- **Order Volume** - a risk rule that monitors the volume of an order.
- **Order (Frequency)** - a risk rule that monitors the frequency of placing orders.
- **Error in Registration/Cancellation of Order** - a risk rule that monitors the number of errors during registration/cancellation of orders.
- **Trade Price** - a risk rule that monitors the price of a trade.
- **Trade (Volume)** - a risk rule that monitors the volume of a trade.
- **Trade (Frequency)** - a risk rule that monitors the frequency of making trades.
- **Error** - a risk rule that monitors the number of any errors.

## Test the boundary of a risk limit

In **Backtest → Risks**, add a rule **Order volume** with action **Stop trading**. For an order of 3 units, conduct three independent tests with thresholds of 4, 3, and 2. Replace the same rule.

In the first case, the order is executed. In the other two cases, the protection mechanism triggers. Equality to the threshold is already sufficient. Verify the value in the warning against the order volume, then open **Trades** and check that the actual execution occurred.

![Order size risk rule](../../../images/designer-volume-risk.png)
