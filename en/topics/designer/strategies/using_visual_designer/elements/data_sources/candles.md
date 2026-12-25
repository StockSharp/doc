# Candles

![Designer Candles 00](../../../../../../images/designer-candles-00.png)

This block is used to construct candles for a specified instrument.

### Incoming Sockets

- **Security** – the instrument for which the candles are to be built with given parameters.

### Outgoing Sockets

- **Candles** – the constructed candles.

### Parameters

- **Series** – the type of candle series and parameters for the specified type;
- **Only Formed** – pass to the output only fully formed candles or any change;
- **Smaller Timeframe** – construct candles from a smaller timeframe;
- **Subscribe on Signal** – subscribe to data only after receiving a trigger.

## Why might the last candle be missing?

On a short history, uncheck the **Only formed** flag and rerun the test. Compare the open time and volume of the last candle with the result when the flag is enabled. The working candle may change several times during the interval completion. A new update of the same candle cannot be considered another final candle. See [Candle Construction from Ticks](../../../../videos/candles_build_ticks.md).

## See Also

[Level 1](level_1.md)
