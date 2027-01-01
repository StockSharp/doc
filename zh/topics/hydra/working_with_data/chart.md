# 图表

打开 **市场数据 → 图表**，选择交易品种、开始日期和结束日期。在左侧竖向工具栏上选择本地已保存的 K 线周期，然后单击 **找**。如需中断读取，单击 **停止**。

![2026 年 12 月 18 日币安 BTCUSDT 的 5 分钟 K 线](../../../images/hydra-chart-pane-00.png)

## 价格与成交量

向下拖动分隔线中间的短横线，即可扩大价格图的显示区域。勾选或取消勾选图例中序列名称旁的复选框，可以显示或隐藏该序列，窗格高度保持不变。

![调整高度后，价格和成交量窗格仍共用时间轴](../../../images/hydra-intraday-chart-volume.png)

要与 [K 线表格](view_and_export/candles.md) 核对，请在表格中选择相同的品种、日期和周期。将鼠标指针移到一根 K 线上，按开盘时间找到对应行，核对开盘价、最高价、最低价、收盘价和成交量。

## 添加 ADX

1. 单击左侧工具栏上的 **ƒx**，选择 **添加面板**。成交量下方会出现一个带独立刻度的窗格。
2. 在新窗格内单击鼠标右键，选择 **指标…**。
3. 搜索 **ADX** 并选中结果，将 **期间** 保持为 14。如果只有一组 K 线，保持勾选 **自动选择K线**。如果有多组，请取消勾选，单击 **好的** 后选择要使用的 K 线。

![选择 ADX，期间设为 14，并自动选择 K 线](../../../images/hydra-chart-adx-picker.png)

Hydra 根据选中的 K 线计算 [ADX](../../api/indicators/list_of_indicators/adx.md)。下方窗格中有三条线。ADX 表示趋势强度，DI+ 和 DI− 用于比较上行和下行的力度。向上拖动指标上方的分隔线，即可放大指标窗格。

![BTCUSDT 的 K 线、成交量以及 ADX、DI+ 和 DI− 三条线共用时间轴](../../../images/hydra-chart-adx.png)

要 [计算和导出指标值](view_and_export/indicators.md)，请打开单独的指标表格。绘图工具的用法见 [终端图表](../../terminal/user_interface/components/chart.md)。

## 另请参阅

[生成K线](candles_generation.md)

[查看和导出](view_and_export.md)
