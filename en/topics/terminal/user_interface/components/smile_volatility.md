# Smile volatility

The **Smile volatility** component is a graphic representation of the expected volatility level for options with the same underlying asset and different strikes.

The options are selected with the same filter as on the [option desk](option_desk.md): the underlying asset, the expiration date, the strike range and the options themselves.

The chart has seven curves: the implied volatility of calls and puts by the best bid, by the best ask and by the last trade price, and, dashed, the **Average** of the call and put volatility at each strike. Under the chart is a table: **Strike**, the **Call** and **Put** volatility (by the last trade price, and if there were no trades, by the best bid or ask) and their **Average**.

![Terminal smile of volatility 00](../../../../images/terminal-smile-of-volatility-00.png)

## Comparison of two lines

Open the option chain and the volatility smile side by side. Use the same underlying, expiry and strike range in both panels. In the legend, keep the two volatility curves for the same option type, one based on the best bid and one on the best ask. Pick a strike and compare the values with the chain at the same instant.

![Bid and ask volatility of call options at five strikes](../../../../images/terminal-volatility-bid-ask.png)

After restart, separately verify the restored filters and incoming new quotes. Saved scale boundaries and marked lines do not fix the option price.

## Recommended content

[Option desk](option_desk.md)

[Positions (options)](positions_options.md)
