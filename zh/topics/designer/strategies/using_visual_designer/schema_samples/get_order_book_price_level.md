# 获取市场深度价格档位

此策略图读取买方第五档的价格。

![Designer 事件模型 00](../../../../../images/designer-event-model-00.png)

将[订单簿](../elements/market_depths/order_book.md)输出连接到**订单簿**类型的[转换器](../elements/converters/converter.md)。

打开**属性**，输入 `Bids[4].Price`，然后单击**应用**。索引从 0 开始，所以索引 4 对应买方第五档。使用 `Bids[4].Volume` 可读取该档数量。缺少该档时，转换器跳过此次更新。

## 当订单簿级别过少时检查结果

在转换器之前插入深度为 3 的[截断订单簿](../elements/market_depths/truncated_order_book.md)。比较转换器输入和输出端口的断点触发情况。即使没有第五档，订单簿快照仍会持续到达。不要将缺失的价格填为零。

## 推荐内容

[策略库](../../../strategy_gallery.md)
