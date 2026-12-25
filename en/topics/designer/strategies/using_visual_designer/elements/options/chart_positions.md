# Chart positions

![Designer Graph options positions 00](../../../../../../images/designer-graph-options-positions-00.png)

The cube is used to display the **Chart of options positions**.

To display the **Chart of options positions**, you need to add the **Chart of options positions** graphic component.

### Incoming sockets

- **Model** – the calculation model (for example, Black-Scholes).
- **Price of the underlying asset** - the price of the underlying asset.

![Designer Graph options positions 01](../../../../../../images/designer-graph-options-positions-01.png)

![Designer Graph options positions 02](../../../../../../images/designer-graph-options-positions-02.png)

## Current valuation and payout at expiration

Pass the options basket and the current futures price to the **Positions (options)** block. Before the test, add the chart component with the same name. The example uses a put with a strike of 105,000 and a call with a strike of 110,000.

Compare the points below the first strike, between strikes, and above the second strike. At expiration date, the intrinsic value of both options between the strikes is zero. When evaluating the position result, account for paid premiums. For the current valuation, remaining time is taken into consideration.

![Two position curves across underlying prices](../../../../../../images/designer-option-profile.png)

## Recommended content

[Black Scholes](black_scholes.md)
