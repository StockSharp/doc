# 从逐笔成交构建K线

从市场数据中选择一个保留逐笔成交的交易品种。指定分钟间隔，并设置 **从此构建 → 逐笔成交**。重复搜索。将开盘价与首次交易价格对比，收盘价与最后一次交易价格对比，最高价和最低价与区间内所有价格对比。成交量等于所有交易成交量之和。

生成一根五分钟 K线，将其成交量与同一时段内五根一分钟 K线的成交量之和进行比较。只比较已结束的周期。若右边界缺少最后一根 K线，请检查[完成条件](../strategies/using_visual_designer/elements/data_sources/candles.md)。

![根据所选时段逐笔数据生成的K线](../../../images/designer-candles-from-ticks.png)

> [!Video https://www.youtube.com/embed/hSvD3JBuUGE]
