# Index

Open **Market Data** and create an index. Before doing so, save the cards for both instruments. For example, set the code `RATIO@BNB`, price step 0.0001, and the expression `BTCUSDT@BNB / ETHUSDT@BNB`. Verify the formula, save it, and then reopen the card.

Compare the closing prices of two candles from the same interval. Divide the first by the second and round the result to four decimal places. For a tutorial pair of candles starting on December 21, 2025, at 00:05 UTC, the result is 29.6723. The peaks of individual candles may occur at different times, so their ratio does not yield the maximum index value.

See also [Index Calculation in Diagram](../strategies/using_visual_designer/elements/data_sources/index.md) and [Index in Hydra](../../hydra/instruments_and_boards/index.md).

![Checking the price ratio formula for two instruments](../../../images/designer-index-expression.png)
