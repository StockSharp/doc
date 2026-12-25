# P&L chart

The Terminal P&L chart displays realized and unrealized profit or loss together with commission. The shared component guide explains the chart elements and their display settings.

See 

[P&L equity](../../../designer/user_interface/components/pnl_equity.md)

## How to verify a chart with tables

Select a portfolio and instrument. In the legend, leave one line to identify the moment of change of realized profit, the cost of open position, and commission. Match the price spike with [your own trades](trades.md).

As long as the position is open, the result may change without a new fill. After partial closing, part of the result is already locked in, while the remainder depends on the current price. Verify that commission is included in the selected final value to avoid deducting it twice.
