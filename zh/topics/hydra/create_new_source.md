# 创建新数据源

要添加自己的数据源，需要实现自定义 [IMessageAdapter](xref:StockSharp.Messages.IMessageAdapter)。具体方法请参阅[创建自己的连接器](../api/connectors/creating_own_connector.md)。创建完成后，将生成的 dll 文件添加到 [Hydra](../hydra.md) 所在文件夹中。

## 测试你的数据源

首次检查时，可以使用一个从本地文件读取预先形成的日K线的适配器。描述交易品种、交易所、价格步长和成交量步长。在搜索时，返回与原始请求标识符匹配的交易品种，并且即使结果为空也需完成搜索。

处理所选区间内的订阅。按UTC开盘时间读取行，并遵守请求边界。为了验证，选择一个品种和一天作为任务中的内容。

![设置单个K线序列和日期范围的 Demo CSV 数据源](../../images/hydra-local-feed.png)

停止任务并通过[K线面板](working_with_data/view_and_export/candles.md)查看结果。将文件中第一条和最后一条记录的时间戳、收盘价和成交量进行对比。对文件中无记录的日期重复此检查。
