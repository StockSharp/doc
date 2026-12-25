# Basket

![Designer Black Basket 00](../../../../../../images/designer-black-basket-00.png)

This block is used to create an option pricing model.

### Incoming Sockets

- **Options** - the strikes for which the model needs to be created.

### Outgoing Sockets

- **Model** - the pricing model (for example, Black-Scholes).

### Parameters

- **Black Model** - a flag indicating whether to create a Black-Scholes model.

![Designer Black Basket 01](../../../../../../images/designer-black-basket-01.png)

## How to check the total delta

Add options on a single underlying instrument to the basket. For verification, use one calculation point, identical strike prices and volatilities. Multiply the delta of each contract by its position, taking into account the sign, and sum up the results. Take into account the position in the underlying instrument if it is included in the calculation.

One timestamp may correspond to multiple updates. Verify the final state after processing both orders by checking the **Trades** and **Positions** tables.

![Calculating delta for a basket of options](../../../../../../images/designer-basket-delta.png)

## See Also

[Black-Scholes](black_scholes.md)
