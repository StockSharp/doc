# 事件模型

[Designer](../../../designer.md) 中的策略图构建方式以事件的生成和后续处理为基础。构建策略时，无法预先知道市场数据变化事件将在何时发生，但可以订阅该事件并对其进行相应处理。

每个具有输出参数的 [Designer](../../../designer.md) 模块都是事件生成器。具有输入参数的模块可以订阅输出参数所生成的事件。订阅事件实际上就是在两个模块之间创建一条连接线。

在此示例中，[订单簿](elements/market_depths/order_book.md)模块将每次更新传给连接的[转换器](elements/converters/converter.md)。转换器读取 `Bids[4].Price`，再把买方第五档的价格传递给连接到其输出的模块。

![Designer 事件模型 00](../../../../images/designer_event_model_00.png)

## 推荐内容

[第一个策略](first_strategy.md)
