# 获取交易品种的最佳价格

此策略图读取所选交易工具的最优买价。

![Designer 获取交易品种的最佳报价 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

交易工具输入保持未连接时，[订单簿](../elements/market_depths/order_book.md)模块接收策略所选交易工具的更新。将订单簿输出连接到[转换器](../elements/converters/converter.md)。

将转换器类型设为**订单簿**。打开**属性**，输入 `BestBid.Price`，然后单击**应用**。每次订单簿更新包含买单时，都会输出最优买价。

## 不完整的配对和超时

回放一段最初只有卖价而没有买价的行情，将[同步超时](../elements/common/sync.md)设为一秒。示例中的下一次更新在 23 秒后到达，不能再与已超时的报价配对。下一组有效报价为 305.26 和 305.22，价差为 0.04。

## 推荐内容

[获取当前持仓](get_current_position.md)
