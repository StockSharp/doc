# Options quoting

![Designer Quoting 00](../../../../../../images/designer-quoting-00.png)

The cube is used to quote options according to the specified parameters.

### Incoming sockets

- **Model** – the calculation model (for example, Black-Scholes).
- **Volume** - the volume of quoting.

### Outgoing sockets

- **Order** - the registered order that can be used to obtain trades on it by using the **Trades** element by the order and displaying it on the chart using the **Chart panel** cube.

### Parameters

- **Quoting** - the parameter by which quoting will be performed. It can take the values **Volatility** (the quoting volume will follow the specified volatility limits) or **Theoretical price** (the quoting volume will follow the specified limits of the theoretical price).
- **Direction** - the direction of quoting can take the values of Purchase and Sell.
- **Minimum** – the minimum value of volatility or theoretical price.
- **Maximum** - the maximum value of volatility or theoretical price.

## How to check quoting limits in the emulator

In an offline test with historical data, select `RIM5@FORTS` as the underlying instrument. Pass the call option model and volume to the quoting block. Check the orders table to confirm that the order is for the option.

To verify, set two price deviations from the theoretical price, for example −600 and −540 points. For each price change, compare the new range with the current state of the existing order. Check separately its repositioning and its own execution.

![Connections and settings of the option quoting block](../../../../../../images/designer-option-quote.png)

## Recommended content

[Derivatives](strikes.md)
