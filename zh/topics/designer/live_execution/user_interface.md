# 界面

在 **实时** 文件夹中打开策略的交易副本。在功能区的 **实时** 选项卡中选择 **组合** 和 **交易品种**。单击 **开始** 运行策略，单击 **停止** 结束运行。

![Designer 中的交易副本](../../../images/designer-interface-live-trade-00.png)

策略选项卡显示图表、订单、成交、持仓和统计信息。可从组件组打开其他面板。参阅[实时交易设置](../user_interface/components/live_settings.md)。

将策略添加到 **实时** 时，Designer 会复制原始[策略图](../strategies/using_visual_designer.md)或[代码](../strategies/using_code.md)。请在 **回测** 文件夹中编辑原始策略。修改原始策略后启动交易副本，Designer 会询问是否更新副本。

![更新交易副本的确认对话框](../../../images/designer-interface-live-trade-01.png)

- **是** 应用原始策略的更改并启动更新后的副本。
- **否** 启动已保存的交易副本。
- **取消** 将策略保持在停止状态。

## 连接并启动一个策略实例

在[策略面板](strategies_dashboard.md)中，将连接状态与策略状态分开检查。选择组合和交易品种后，仅运行所需的代码行，并确保该特定文档的图表更新。要停止，选择相同的代码行并等待完成。程序在停止策略实例后可能仍保持连接状态。

## 另请参阅

[连接设置](../connections_settings.md)
