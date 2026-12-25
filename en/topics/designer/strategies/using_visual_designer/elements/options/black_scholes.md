# Black-Scholes

![Black-Scholes option model block in Designer](../../../../../../images/designer-black-scholes-00.png)

This block is used to create an option pricing model.

### Incoming Sockets

- **Option** – a contract for which a model is created.

### Outgoing Sockets

- **Model** - the pricing model (for example, Black-Scholes).

### Parameters

- **Black model** — enable for Black model, disable for Black-Scholes model.

## How to select a model and verify the premium

Submit an option contract to the input **Option**. For the Black-Scholes model, leave the **Black model** checkbox disabled. For the Black model, enable the checkbox. Pass the output **Model** to the block [Greeks](greeks.md).

In this example, select a call option with a strike of 110,000, choose **Premium** and set the standard deviation to 0.28. Change only the underlying price and compare the results at the same timestamp. Keep the valuation date and volatility fixed while checking the model.

![Premium calculation selected in the Greeks block](../../../../../../images/designer-option-premium.png)

## See Also

[Hedging](hedging.md)
