# 篮子

![Designer Black-Scholes 组合 00](../../../../../../images/designer-black-basket-00.png)

该模块用于创建期权定价模型。

### 输入端口

- **期权** – 要为其创建模型的执行价。

### 输出端口

- **模型** – 定价模型（例如 Black-Scholes）。

### 参数

- **Black 模型** – 指定是否创建 Black-Scholes 模型的标志。

![Designer Black-Scholes 组合 01](../../../../../../images/designer-black-basket-01.png)

## 如何检查总delta

将单一基础交易品种的期权添加到组合中。为验证，使用一个计算点，相同的行权价格和波动率。将每个合约的delta乘以其持仓量（考虑符号），并求和。如果基础交易品种包含在计算中，则需考虑其持仓量。

一个时间戳可能对应多个更新。通过检查**成交**和**持仓**表来验证处理两个委托后的最终状态。

![计算一篮子期权的 Delta](../../../../../../images/designer-basket-delta.png)

## 另请参阅

[布莱克-斯科尔斯](black_scholes.md)
