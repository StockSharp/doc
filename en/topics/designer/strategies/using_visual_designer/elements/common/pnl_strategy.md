# P&L strategy

![Designer StrategyPnLDiagramElement 00](../../../../../../images/designer-strategypnldiagramelement-00.png)

The element provides the strategy P/L information.

## Outgoing sockets

- **P\/L unrealized** – is the numerical value of the unrealized profit\/loss.
- **P\/L realized** – is the numerical value of the realized profit\/loss.
- **Commission fee** – is the numerical value of the commission fee.

## How to verify three results

Set breakpoints on the outputs for realized P&L, unrealized P&L and commission. With a position open, compare the change in unrealized P&L with the instrument price. The unrealized amount returns to zero when the position is fully closed.

To verify the net result, add the realized and unrealized components and subtract commission once. In the control calculation: −0.76 + 0 − 0.20 equals −0.96. Compare this with the [statistics](../../../../user_interface/components/statistics.md) at the same point in time.

![Realized profit, unrealized profit and commission in the diagram](../../../../../../images/designer-pnl-components.png)

## Recommended content

[Prev Value](prev_value.md)
