# 自定义K线

用户可以选择K线的 **自定义类型**，自行指定要构建的K线。K线会即时动态生成。

![Hydra K线类型 00 00](../../../images/hydra-type-candle-00-00.png)

下面来看一个构建示例。**ByBit** 交易所不提供 10 分钟时间周期的K线。

![Hydra K线类型 00 01](../../../images/hydra-type-candle-00-01.png)

获取此类K线的步骤如下：

1. 选择 **自定义** K线。
2. 在设置中选择 **TF** K线，并将时间周期设为 10 分钟。
3. 在 **从此构建** 字段中指定用于构建K线的数据：**逐笔成交**（ByBit 没有订单日志）。![Hydra K线类型 00 02](../../../images/hydra-type-candle-00-02.png)
4. 设置下载时间范围。可以看到，K线名称旁边出现了 **已生成** 标记。![Hydra K线类型 00 03](../../../images/hydra-type-candle-00-03.png)
5. 单击开始，程序开始下载数据。![Hydra K线类型 00 04](../../../images/hydra-type-candle-00-04.png)
6. 打开K线部分并[查看下载的数据](../working_with_data/view_and_export.md)。![Hydra K线类型 00 06](../../../images/hydra-type-candle-00-06.png)

可以看到，数据已成功接收。

下面再看一个需要获取 [RangeCandleMessage](xref:StockSharp.Messages.RangeCandleMessage) 的示例：

1. 选择 **自定义** K线。
2. 在设置中选择 **范围** K线，并将数值设为 10。
3. 在 **从此构建** 字段中指定用于构建K线的数据：**逐笔成交**。![Hydra K线类型 00 07](../../../images/hydra-type-candle-00-07.png)
4. 设置下载时间范围。
5. 单击开始，程序开始下载数据。![Hydra K线类型 00 08](../../../images/hydra-type-candle-00-08.png)
6. 打开K线部分并[查看下载的数据](../working_with_data/view_and_export.md)。![Hydra K线类型 00 09](../../../images/hydra-type-candle-00-09.png)

## 设置七分钟间隔

选择时间框架的K线。将天、小时和秒设置为零，然后在分钟字段中输入7。如果只显示一个字段且选择了逐笔成交 K线类型，则该值表示交易数量。保存前请确认类型。选择输入数据，并验证所需日期范围内的覆盖情况。提供1分钟和5分钟K线的数据源可能不包含7分钟的K线系列。
