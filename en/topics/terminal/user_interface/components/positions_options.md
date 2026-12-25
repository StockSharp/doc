# Positions (options)

**Positions (options)** is a graphic display of the position by options: how its indicator depends on the price of the underlying asset.

The options are selected with the same filter as on the [option desk](option_desk.md): the underlying asset, the expiration date, the strike range and the options themselves. The "what if" calculation under the filter shows the position at another price of the underlying asset and on another date.

The **Value** list selects what to plot: **P&L**, **Delta**, **Gamma**, **Theta**, **Vega** or **Rho**. Under the chart is a table of values by the prices of the underlying asset: **Price**, the P&L now, the P&L at **Expiration** and the Greeks.

![Terminal Graph options positions 00](../../../../images/terminal-graph-options-positions-00.png)

## Scenario check with two options

The example models a long call and a long put with the same expiration date and a strike price of 47,000. The chart shows the current value and the payoff at expiration. Changing the scenario sends no orders.

![Current value and expiry payoff for a two-leg option position](../../../../images/terminal-option-two-legs.png)

In the 47,000 row the payoff at expiration is zero, while the value before expiration may be positive. At an underlying price of 47,094 the call pays 94 per unit. At 46,906 the put pays the same amount. These amounts exclude premiums and commissions.

Move the settlement date while keeping the contract term unchanged. Then open the options selection, remove the put from the right list, and confirm the change. At expiration, only the right side of the payoff graph will remain. To return to the original scenario, add the put back and reset the date.

## Recommended content

[Option desk](option_desk.md)
