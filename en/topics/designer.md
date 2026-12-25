# Designer

**Designer** is an application for creating trading strategies, backtesting them on historical data, and managing strategies in live trading. Designer supports two ways to create strategies:

1. [Visual Designer](designer/strategies/using_visual_designer.md) does not require programming skills. Strategies are built by combining blocks and connecting them with lines, so the full workflow is shown visually.
2. [Code-based strategies](designer/strategies/using_code.md) are intended for experienced programmers. Strategies written in **C#**, **F#**, or **Python** usually run faster than visual strategies and are not limited by the available visual blocks. You can write strategies directly in **Designer** or in a C# development environment such as **Microsoft Visual Studio**, using the [API](api.md) library for professional trading algorithm development.

![StockSharpTitle 0](../images/stocksharp-overview.png)

## First launch without a connection

To get familiar with Designer, open [a ready-made diagram](designer/videos/beginning.md) and run it on [local history](designer/market_data_storage.md). If you want to modify entry rules, first [make a copy](designer/user_interface/schemas.md). This way, the original strategy will remain available for comparison.

## Recommended content

[Installing Designer](designer/installing_designer.md)
