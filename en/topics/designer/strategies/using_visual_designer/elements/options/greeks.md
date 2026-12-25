# Greeks

![Designer Greek 00](../../../../../../images/designer-greek-00.png)

This block is used to calculate the main "Greeks": Delta, Gamma, Vega, Theta, Rho at the current moment.

### Incoming Sockets

- **Model** - the calculation model (for example, Black-Scholes).
- **Price of the Underlying Asset** - the price of the underlying asset.
- **Maximum deviation** is the volatility expressed as a fraction for calculating the premium and the Greeks.
- **Premium** - the option price. The block uses it to find the implied volatility when **Value** is IV; it is not needed for the other values.

### Outgoing Sockets

- **Result** — the selected indicator, premium, or implied volatility.

### Parameters

- **Value** - can take the type of "Greek" Delta, Gamma, Vega, Theta, Rho, as well as Premium (the option price by the model) and IV (the implied volatility in percent from the **Premium** input), and determines what value will be output from the block.

## How to check delta

To calculate the premium and the Greeks, enter volatility as a fraction. For example, enter 0.28 for 28%. For the inverse calculation, choose implied volatility and pass the option price to the **Premium** input. The output expresses volatility as a percentage.

Keep the time and all other model parameters fixed. Starting from an underlying price of 109,960, calculate the premiums at 109,970 and 109,950. Divide the difference between the premiums by 20. Compare the estimate with delta at the starting price. This example uses a change of one percentage point for vega and rho, and one day for theta.

![Choosing a Greek for one option](../../../../../../images/designer-option-greeks.png)

## See Also

[Hedging](black_scholes.md)
