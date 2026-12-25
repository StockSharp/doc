# Hedging

> [!NOTE]
> This page documents a legacy block omitted from the current Designer palette.

The cube is used to hedge positions on options.

### Incoming sockets

- **Model** – the calculation model (for example, Black-Scholes).
- **Instrument** – the instrument, the underlying asset.
- **Volume** - the numerical value of the volume.
- **Position by underlying asset** – the position by the underlying asset.
- **Flag** – the signal (flag) that initiates the hedging process.

### Outgoing sockets

- **Order** – the registered order that can be used to obtain trades on it by using the Trades element by the order and displaying it on the chart using the Chart panel cube

### Parameters

- **Hedging type** - the hedging type, it can take the values Delta, Gamma, Vega, Theta, or Rho.

## How to check an old diagram

Start with the [basket](basket.md) and delta calculation in the current palette. Use a single snapshot to compare the values after each fill and after the second trade. Calculating risk alone does not submit a hedging futures order. When migrating the diagram, test the decision logic, volume limit and fill confirmation separately in the local emulator.

## Recommended content

[Options quoting](options_quoting.md)
