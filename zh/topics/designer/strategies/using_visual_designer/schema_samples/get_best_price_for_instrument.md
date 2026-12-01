# 获取交易品种的最佳价格

此策略图读取所选交易工具的最优买价。

![Designer 获取交易品种的最佳报价 00](../../../../../images/designer_get_best_quote_for_instrument_00.png)

交易工具输入保持未连接时，[订单簿](../elements/market_depths/order_book.md)模块接收策略所选交易工具的更新。将订单簿输出连接到[转换器](../elements/converters/converter.md)。

将转换器类型设为**订单簿**。打开**属性**，输入 `BestBid.Price`，然后单击**应用**。每次订单簿更新包含买单时，都会输出最优买价。

## 推荐内容

[获取当前持仓](get_current_position.md)
