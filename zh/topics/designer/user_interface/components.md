# 组件

程序窗口和策略文档各自拥有独立的面板。例如，**日志**面板在**通用**选项卡上显示应用程序消息，而**成交**面板在**回测**选项卡上与所选策略相关。在移动面板之前，请检查其组的标题。有关如何将其固定到期望的边缘的信息，请参见 [工作区](workspace.md)。

在测试或交易过程中，需要对整个过程进行全面控制。为了实现完整的控制和分析，[Designer](../../designer.md) 提供了多种图形组件，可以在 **功能区** 的 **组件** 组中选择并添加：

![Designer 组件](../../../images/designer-components.png)

- [图表](components/chart.md) - 显示K线和／或指标。包含策略中的所有[图表面板](../strategies/using_visual_designer/elements/common/chart.md)模块。
- [P/L](components/pnl_equity.md) - 显示未实现盈亏、已实现盈亏和佣金图表。
- [成交](components/trades.md) - 显示成交表，其中包含策略全部成交的完整信息。
- [订单](components/orders.md) - 显示订单表，其中包含策略全部订单的完整信息。
- [持仓](components/positions.md) - 显示策略所用交易品种的持仓表。
- [统计](components/statistics.md) - 显示按盈亏、成交、持仓和订单分类的表格，其中包含策略绩效数据。
- [逐笔成交](components/tick_trades.md) - 显示逐笔成交表，其中包含所选交易品种全部成交的完整信息。
- [持仓图表](components/positions.md) - 显示持仓图表。
- 属性 - 显示[回测设置](components/backtesting_settings.md)表或[实盘设置](components/live_settings.md)表。
- [策略图](../strategies/using_visual_designer/diagram_panel.md) - 显示策略图设计器。
- [源代码](../strategies/using_code.md) - 显示用于创建或编辑源代码策略的窗口。
- [DLL](../strategies/using_dll/dll_panel.md) - 显示 DLL 元数据的窗口，用于基于现有 DLL 创建策略。
- [期权持仓图表](../strategies/using_visual_designer/elements/options/chart_positions.md) - 显示期权持仓图表。
- [期权面板](../strategies/using_visual_designer/elements/options/option_desk.md) - 显示期权表。
- [订单簿](components/order_book.md) - 显示买入和卖出限价订单表。
- [订单日志](../../terminal/user_interface/components/order_log.md) - 显示订单表，其中包含所选交易品种全部订单的完整信息。
