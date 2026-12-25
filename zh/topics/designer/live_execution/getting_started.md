# 为实时交易添加一个策略

要将策略添加到 **实盘交易**，请在[策略图面板](../user_interface/schemas.md)的 **回测** 文件夹中右键单击所需策略，然后选择 ![Designer 交易 00](../../../images/designer-live-trade-00.png) **交易**。该策略会被添加到 **策略图面板** 的 **实盘** 文件夹中。

![Designer 交易 01](../../../images/designer-live-trade-01.png)

也可以在 **回测** 选项卡中单击 ![Designer 交易 00](../../../images/designer-live-trade-00.png) **交易** 按钮，将策略添加到实盘交易。

![Designer 交易 02](../../../images/designer-live-trade-02.png)

**实盘** 文件夹包含已添加并准备在实盘交易中运行的策略。正在运行的策略以 ![Designer 线路面板 02](../../../images/designer-panel-circuits-02.png) 图标标记，已停止的策略则以 ![Designer 线路面板 03](../../../images/designer-panel-circuits-03.png) 图标标记。

## 如何在开始之前验证副本

从相应的文件夹中打开一个交易副本。确保原始策略保留在 **回测** 中。进行示例测试时，使用 `Sample candles` 和 [演示连接](../connections_settings.md)。该流程图具有K线源和向图表的输出，但没有交易委托。

在副本中选择同一市场板块的交易品种和模拟投资组合。检查属性中是否还保留着回测时覆盖品种的设置。移入 **实时** 组并不会自动启动该实例。

![从回测策略菜单创建交易副本](../../../images/designer-trading-copy.png)

## 推荐内容

[用户界面](user_interface.md)
