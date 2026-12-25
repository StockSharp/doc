# 图表

![Designer 图形面板 00](../../../../../../images/designer-panel-graphics-00.png)

**图表面板**模块将数据发送到[图表](../../../../user_interface/components/chart.md)面板的一个区域。选中模块并打开**高级设置**，即可在**图表元素**组中找到各个序列。

在 K 线、指标、订单或成交所在行单击**添加**（+）。将数据源连接到模块的新输入。

![添加序列](../../../../../../images/designer-panel-graphics-01.png)

在对应行选择一个序列，然后单击**属性**。单击**好的**应用更改。

![图表序列的设置](../../../../../../images/designer-panel-graphics-03.png)

选择要删除的序列并单击**移除**（×）。该序列的输入及其连线也会被删除。

![移除选中的序列](../../../../../../images/designer-panel-graphics-02.png)

水平轴和垂直轴所在行分别显示相应方向的轴数。单击铅笔图标（**编辑**）打开坐标轴列表。单击圆形箭头（**重置**）可移除添加的轴并保留默认轴。

![Designer 图形面板 04](../../../../../../images/designer-panel-graphics-04.png)

[图表](../../../../user_interface/components/chart.md) 面板会显示所有传入 **图表面板** 模块的数据。不同的K线序列需要使用不同的 **图表面板** 模块。相应的图表区域会自上而下排列，每个区域仅显示与其对应的图形元素（K线序列、指标、成交等）。示例中，上方图表显示K线、两个指标和成交，分别对应上方模块的四个输入参数；下方图表则只显示K线。有关 [图表](../../../../user_interface/components/chart.md) 面板的更多信息，请参阅 [图表](../../../../user_interface/components/chart.md) 章节。

## 如何连接第一系列

在**图表面板**中添加一个K线图系列。将输出的**K线**连接到新出现的输入端，并打开**图表**组件。启动应用程序后，将鼠标悬停在特定的K线上。在图例中，验证开盘价、最高价、最低价、收盘价和成交量与[该时间段的数据](../../schema_samples/display_candles_on_chart.md)是否一致。

![K线图例中的时间、价格和成交量](../../../../../../images/designer-candle-legend.png)

## 推荐内容

[交叉](crossing.md)
