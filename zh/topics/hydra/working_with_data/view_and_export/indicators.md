# 指标

在打开的面板中选择交易品种和所需时间范围，指定用于构建指标的数据类型，设置[指标](../../../api/indicators/list_of_indicators.md)及其参数，然后单击 ![Hydra 查找按钮](../../../../images/hydra-find.png) 按钮：

![Hydra 导出指标](../../../../images/hydra-export-indicator.png)

要查看数值图表，只需单击 ![Hydra K线](../../../../images/hydra-candles.png) 按钮。

![Hydra 导出指标视图](../../../../images/hydra-export-indicator-view.png)

可以将接收到的数据[导出为所需格式](../export_data.md)。

## 计算验证

对于周期为3的SMA，将前三个收盘价相加后除以3。对于第二个完整值，排除第一个收盘价，加上第四个收盘价。按K线时间对点进行匹配。当从五分钟切换到十五分钟时，周期为3的区间现在覆盖45分钟，而不是15分钟。

![SMA 参数和按时间排列的数值](../../../../images/hydra-indicator-values.png)
