# 快速入门

启动已安装的应用程序或[从源代码构建 Shell](installing_shell.md)。首次回测时，本地历史数据和分布中的策略已足够。

## 主窗口

在窗口顶部，可在 [常规](user_interface/common.md)、[实时](user_interface/real_time.md) 和 [模拟](user_interface/emulation.md) 之间切换标签页。在底部，打开 [日志](user_interface/log.md) 查看策略消息。

![策略列表、所选实例设置和结果面板](../../images/shell-run-workspace.png)

Shell 写入的所有内容（连接设置、窗口布局、策略列表、导入的 Designer 方案以及本地行情存储）都保存在可执行文件旁边的 `Data` 文件夹中。

## 在历史数据上运行策略

1. 打开 **模拟**，点击顶部面板上的绿色 **+**。
2. 选择 **SMA 策略** 并单击 **OK**。每次选择都会添加一个独立的实例。

![选中 C# 和 Strategy.cs 的 Shell 模板](../../images/shell-code-templates.png)

3. 在新的策略行中点击齿轮图标。在**设置**面板中，打开**参数**。检查交易品种、`backtest`组合、成交量、K线间隔和移动平均周期。
4. 在**历史**选项卡中，指定保存数据的时间段、文件夹和格式。返回策略线并点击左侧的绿色三角形。
5. 等待计算完成。在右侧打开 **我的成交**，并验证图表上的标签与第一次操作是否一致。如果列表为空，请检查 [历史数据可用性](user_interface/emulation.md)。

要测试自己的逻辑，[选择一个代码模板并开始调试](create_strategy.md)。

## 连接

打开连接设置并选择所需的连接器。有关连接配置方法，请参阅[连接设置](connections_settings.md)。

然后单击 **连接**。连接状态显示在状态栏中以及该按钮旁边。

连接成功后，[常规](user_interface/common.md)选项卡中会显示通过连接接收到的投资组合、交易品种、订单和自有成交。

![Shell 常规 00](../../images/shell-common-00.png)

## 实盘中的策略

打开[实盘](user_interface/real_time.md)选项卡。

首次运行时，请使用演示账户。通过 **+** 添加策略，选择该连接对应的交易品种和组合。检查已打开的委托和持仓情况。仅运行所需的代码行。关闭流程及账户对账在 [实时](user_interface/real_time.md) 部分中有说明。

## 推荐内容

[常规](user_interface/common.md)

[实盘](user_interface/real_time.md)

[模拟](user_interface/emulation.md)
