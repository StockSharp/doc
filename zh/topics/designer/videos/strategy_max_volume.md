# 最大成交量策略

将 [逐笔成交](../strategies/using_visual_designer/elements/data_sources/ticks.md) 提交到自己的元素中。存储分钟开始时间、最大成交量以及交易价格。条件 `tick.Volume <= _maximum` 可以跳过小于或等于最大值的值。为了验证，可暂时将其替换为 `tick.Volume < _maximum`。当成交量相等时，调试器中应出现一个额外的断点。交易委托并非必需体验内容。

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
