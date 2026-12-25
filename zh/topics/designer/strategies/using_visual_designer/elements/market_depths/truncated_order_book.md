# 截断市场深度

![截断市场深度 截图](../../../../../../images/designer-marketdepthtruncatediagramelement-00.png)

该模块用于获取截断到指定深度的市场深度。

### 输入端口

- **订单簿** 是需要截断的市场深度。

### 输出端口

- **订单簿** 是截断后的市场深度。

### 参数

- **深度** – 市场深度的最大档数。

## 检查订单簿深度限制

每侧保留三个层级，并将结果传递给 [转换器](../converters/converter.md)。对于买入委托，指定 `Bids[2].Price`。在第一个截图示例中，价格为 305.21。选择 `Bids[4].Price` 将不会生成信号，因为第五层级已被排除。同样，检查卖盘侧的 `Asks[2].Price`。

![限制盘口的报价档数](../../../../../../images/designer-depth-limit.png)

## 推荐内容

[隐含波动率市场深度](../options/iv_book.md)
