# 指数与配对交易

基于收盘价构建[两个交易品种](../strategies/using_visual_designer/elements/data_sources/index.md)的索引。分别计算同一交易对可执行报价之间的差值。在历史数据的副本中，将第二个交易品种的更新时间向后移动三秒。例如，在莫斯科时间13:00:23时，该交易对变得不完整。下一个信号仅在两个时间点在指定窗口内重合且满足价格条件时才有效。

> [!Video https://www.youtube.com/embed/Ykto-tjzTGk]
