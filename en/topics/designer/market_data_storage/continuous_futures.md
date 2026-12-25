# Continuous futures

In **Market Data**, create a continuous instrument. On the **Expiration** tab, add contracts in order and set the rollover time for each of them. Verify the trading venue time zone.

For the boundary of September 25, 2026, at 08:00:00 UTC, a candle starting at 08:00 belongs to the September contract. At 08:05, the December contract is already in use. If the boundary is moved to 07:59:59, the candle at 08:00 will fall into the December portion. Match the price with the candle of the original contract. A gap at the boundary may be explained by the contract stitching itself.

See also [Continuous Futures in Hydra](../../hydra/instruments_and_boards/continuous_futures.md).

![Two futures contracts in rollover order](../../../images/designer-rollover-chain.png)
