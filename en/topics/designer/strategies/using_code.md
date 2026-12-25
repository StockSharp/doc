# Programming Languages

Follow the [code editor and debugger guide](using_code/editor.md) to step through a strategy on historical data and inspect its variables.

[Designer](../../designer.md) supports three programming languages for creating trading strategies:

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md) 
- [Python](using_code/python.md)

Extensive strategy samples in C# and Python are available in the [AlgoTrading API folder](https://github.com/StockSharp/AlgoTrading/tree/main/API). All of them work with the [Designer](../../designer.md).

## C#

C# is the main language for developing trading strategies. All components, examples and core code are written in C#. C# provides full access to the entire [S#](../../api.md) platform architecture.

## F#

F# is a functional programming language from Microsoft. Trading strategies in F# have full access to all API capabilities and can be used for both testing and live trading.

## Python 

Python integration allows writing trading strategies using the Python programming language, making it easier for Python developers to work with the platform.

## Feed several blocks from one candle source

On each language you can create your own element, compile it, and connect it to the **Candles** output on the diagram. Choose an example based on the task.

- [C#](using_code/csharp/creating_your_own_cube.md) — route the value to one of two outputs and check different thresholds at two instances.
- [F#](using_code/fsharp/creating_your_own_cube.md) — pass the candle body size only upon condition fulfillment.
- [Python](using_code/python/creating_your_own_cube.md) — get the close price and verify it in the debugger.

Before starting, verify the input type. To calculate the candle body, the block requires both prices, so connect a complete candle to it.
