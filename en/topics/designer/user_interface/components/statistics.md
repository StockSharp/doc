# Statistics

The **Statistics** component is a table grouped by categories: P/L, Trades, Positions, Orders. Statistics help to assess the correctness and performance of the strategy. For example, the sample strategy SMA cannot have more than 1 position. Statistics also help to evaluate the strategy's performance by other qualitative parameters, such as maximum drawdown, relative drawdown, recovery factor, etc.

![Designer Statistics 00](../../../../images/designer-statistics-00.png)

## Why can there be more fills than closed trades?

In the example with moving average crossover, ten fills were obtained. In the statistics, three profitable and six loss-making closed trades are recorded. At the end of the test, the position is not zero. The last open position still does not have a close.

In this backtest, the realized result equals −0.76, the position revaluation is +0.95, and commission is zero. The total amount is +0.19. Compare it with the last point on the [profit and loss chart](pnl_equity.md). With partial fills, the number of rows in the trades table alone does not indicate the number of closed positions.

## Check the result of a closed position

Verify that the purchase volume equals the sale volume and that the final position is zero. Calculate the result based on execution prices and subtract the commission. Compare it with the net profit. Two fills may result in one closed trade.

In the control example, selling three shares at a penny more changes the result from 1.39 to 1.42 while keeping the commission unchanged. For profit drop verification, compare values in identical units.

![Net profit, commission and maximum drawdown](../../../../images/designer-closed-statistics.png)

## See Also

[Debugging](../../backtesting/debugging.md)
