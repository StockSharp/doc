# 编程语言

参阅[代码编辑器和调试器使用指南](using_code/editor.md)，了解如何用历史数据单步运行策略并查看变量值。

[Designer](../../designer.md) 支持三种用于创建交易策略的编程语言：

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md) 
- [Python](using_code/python.md)

[AlgoTrading API 文件夹](https://github.com/StockSharp/AlgoTrading/tree/main/API)中提供了大量 C# 和 Python 策略示例，所有示例都可以在 [Designer](../../designer.md) 中使用。

## C#

C# 是开发交易策略的主要语言。所有组件、示例和核心代码均使用 C# 编写。通过 C# 可以完整访问 [S#](../../api.md) 平台的全部架构。

## F#

F# 是 Microsoft 推出的函数式编程语言。使用 F# 编写的交易策略可以访问全部 API 功能，并可用于测试和实盘交易。

## Python

Python 集成支持使用 Python 编写交易策略，使 Python 开发者能够更方便地使用该平台。

## 从一个K线源喂入多个模块

在每种语言中，您可以创建自己的元素，编译它，并将其连接到流程图上的**K线**输出。根据任务选择一个示例。

- [C#](using_code/csharp/creating_your_own_cube.md) — 将值路由到两个输出之一，并在两个实例处检查不同的阈值。
- [F#](using_code/fsharp/creating_your_own_cube.md) — 仅在条件满足时传递K线实体大小。
- [Python](using_code/python/creating_your_own_cube.md) — 获取收盘价并在调试器中验证它。

开始之前，请验证输入类型。要计算K线实体，该模块需要两个价格，因此请将其连接到一个完整的K线。
