# 获取当前持仓

此策略图计算反转持仓所需的订单数量。

![Designer 确定成交量位置 00](../../../../../images/designer-determination-of-volume-position-00.png)

两个输入均保持未连接时，[持仓](../elements/positions/current.md)模块读取策略所选交易工具和投资组合的持仓。将其输出连接到两个**公式**模块的 `pos` 输入。

使用 `pos + 1`，并将**验证**设为 `pos == 0`。持仓为零时，该分支返回初始数量 1。使用 `abs(pos) * 2` 和验证条件 `pos != 0` 计算反转已有持仓所需的数量。

将两个公式的输出接入**数值**类型的**组合**模块。只有满足自身验证条件的分支才会输出数值。

## 推荐内容

[获取市场深度价格档位](get_order_book_price_level.md)
