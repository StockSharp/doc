# Strikes

![Designer Derivatives 00](../../../../../../images/designer-derivatives-00.png)

The cube is used to obtain a list of options by a specified filter.

### Incoming sockets

- **Instrument** – the instrument, the underlying asset.

### Outgoing sockets

- **Options** - the list of options by the underlying asset.

### Parameters

- **Option type** – the option type can be Call option or Put option.
- **Expiry date** - expiry date of option.
- **Strike (←)** — number of steps below the central strike. An empty field leaves this side unrestricted.
- **Strike (→)** — number of steps above the central strike. At a step of 500, a shift of three steps corresponds to 1,500 points.

## Select two options with the same strike

Specify the underlying asset, expiration date, and type **Call** or **Put**. Shifts left and right are defined by the number of steps along available strike prices. To verify, first set both boundaries to zero, then compare with the range consisting of one step to the left and two steps to the right.

On the sample dataset `RIM5@FORTS` with expiration date June 19, 2025, and without selection by type, the central strike 110,000 yields two contracts. If only one contract arrives, verify the type and the presence of both entries in the reference list.

![Option type, expiration and strike range](../../../../../../images/designer-strike-filter.png)

## Recommended content

[Crossing](../common/crossing.md)
