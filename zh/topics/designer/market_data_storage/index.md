# 索引

打开 **市场数据** 并创建一个指数。在执行此操作之前，请保存两个交易品种的卡片。例如，设置代码 `RATIO@BNB`，价格步长为 0.0001，表达式为 `BTCUSDT@BNB / ETHUSDT@BNB`。验证公式，保存后重新打开该卡片。

比较同一时间区间内两根K线的收盘价。将第一根K线的价格除以第二根K线的价格，并四舍五入到小数点后四位。对于一对始于2025年12月21日00:05 UTC的教程K线，计算结果为29.6723。由于各K线的峰值可能出现在不同时间，因此该比值不会产生最大指数值。

另请参见 [流程图中的指数计算](../strategies/using_visual_designer/elements/data_sources/index.md) 和 [Hydra中的指数](../../hydra/instruments_and_boards/index.md)。

![验证两个品种的价格比公式](../../../images/designer-index-expression.png)
