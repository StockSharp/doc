# Pair Trading

In the sample backtest, compare selling one unit of Sberbank with buying two units of Gazprom. Use the best bid for the sale and the best ask for the purchase. Pass the prices to [Synchronization](../strategies/using_visual_designer/elements/common/sync.md). After the signal, check both orders, both fills and the sign of each position. A fill on one leg does not guarantee a fill on the other.

> [!Video https://www.youtube.com/embed/PlmuMwGAL4o]
