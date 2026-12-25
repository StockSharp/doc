# Portfolio optimization

The [Designer](../../designer.md) has the ability to test one strategy on various securities at the same time. To do that, click the [Optimization](brute_force.md) button.

![Designer Portfolio testing](../../../images/designer-portfolio-testing.png)

In the optimization parameters, set the **Security** parameter, select from the list the securities for which you want to perform testing. In the **Ribbon**, set the testing period and the market-data storage. After clicking the **Start** button, the testing will start on all securities simultaneously.

Hold **Ctrl** while selecting rows in the instrument picker to include several securities.

## One setting for two instruments

Select both instruments in the list while holding **Ctrl**. For a fast moving average, place both boundaries at 15. For a slow one, set them at 30. Ensure that two launches are expected and both use the specified values.

For April 1, 2025, in the sample history, gains of 0.36 and a position of +1 were recorded for `SBER@MICEX`, and losses of −0.31 with a zero position for `GAZP@TQBR`. Open separate trades for Gazprom and verify two losses of 0.19 and 0.12. Individual run results do not simulate the division of a single balance among instruments.

![Separate result rows for SBER and GAZP](../../../images/designer-multi-security.png)
