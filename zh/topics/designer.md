# Designer

**Designer** 是一款用于创建交易策略、使用历史数据测试策略以及管理实盘交易策略的程序。Designer 提供以下策略创建方式：

1. [使用可视化设计器](designer/strategies/using_visual_designer.md)：无需编程技能。通过组合模块并使用连接线将其连接起来即可创建策略，整个策略构建过程都会以可视化方式呈现。
2. [使用代码](designer/strategies/using_code.md)：适合偏好代码开发的有经验程序员。使用 **C#**、**F#** 或 **Python** 编写的策略通常比使用可视化设计器创建的策略运行得更快。与功能受模块限制的可视化方案不同，代码策略在创建时没有此类限制，可以实现任意算法。策略既可以直接在 **Designer** 中开发，也可以在 C\# 开发环境中编写（其中最常用的是 **Microsoft Visual Studio**），并使用面向专业交易算法开发的 C\# 程序库和 [API](api.md)。

![Designer 截图](../images/stocksharp-overview.png)

## 首次启动时无需连接

为了熟悉 Designer，打开[一个现成的流程图](designer/videos/beginning.md)并在[本地历史](designer/market_data_storage.md)上运行它。如果想要修改入场规则，首先[复制一份](designer/user_interface/schemas.md)。这样原始策略仍可保留用于对比。

## 推荐内容

[安装 Designer](designer/installing_designer.md)
