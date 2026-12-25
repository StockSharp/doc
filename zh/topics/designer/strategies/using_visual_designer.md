# 使用模块

## 如何构建第一个分支

在面板中找到**K线**，将其拖动到画布上。添加一个**指标**，选择其类型和周期。将K线的输出连接到指标的输入。将鼠标悬停在每个连接器上并匹配类型。为了验证，无需连接交易指令。

![画布上的K线输出和指标输入](../../../images/designer-palette-connection.png)

使用模块不需要编程技能。创建策略时，只需组合模块并用连接线将它们连接起来，即可直观展示完整的工作流程。

要添加新策略，可以在 **通用** 选项卡中单击 **添加** ![Designer 线路面板 01](../../../images/designer-panel-circuits-01-button.png) 按钮，然后选择 **策略**。也可以在 **策略图** 面板中右键单击 **回测** 文件夹，再在下拉菜单中单击 **添加** ![Designer 线路面板 01](../../../images/designer-panel-circuits-01-button.png) 按钮：

![Designer 创建策略 00](../../../images/designer-creation-of-strategy-00.png)

单击 **添加** ![Designer 线路面板 01](../../../images/designer-panel-circuits-01-button.png) 按钮后，会显示用于选择策略内容类型的窗口：

![Designer 创建策略 02](../../../images/designer-creation-of-strategy-02.png)

要使用模块创建策略，请选择 **策略图** 选项卡。还可以选择一个模板作为初始策略图。

单击 **确定** 后，新策略会显示在 **策略图** 面板的 **回测** 文件夹中。工作区中还会出现对应的策略选项卡；切换到该选项卡时，功能区中会自动打开 **回测** 选项卡。在 **策略图** 面板中右键单击策略，可以通过显示的菜单重命名策略或执行其他操作。

![Designer 创建策略 01](../../../images/designer-creation-of-strategy-01.png)

策略选项卡包含 **策略图** 面板（参阅[策略设计器](using_visual_designer/diagram_panel.md)），以及用于显示策略测试结果的其他[图形组件](../user_interface/components.md)选项卡。有关策略测试的详细说明，请参阅[回测示例](../backtesting/getting_started.md)。

## 将两个指标连接到一个数据源

在新工作表中，添加一个**K线**和两个**指标**实例。对于每个指标，选择SMA。将周期分别设置为10和80。从一根K线的输出端分别连接到每个指标的输入端。第二个移动平均线应基于同一根K线计算，因此不要将第二个SMA的输入连接到第一根K线的输出端。

![从 m5 分别连到 SMA 10 和 SMA 80](../../../images/designer-sma-shared-candle.png)

依次选择两个指标，并检查其属性中的周期。逐步检查 [K线传输](../backtesting/debugging/step_by_step_execution.md)。当指标具有自由输出时，该流程图验证计算过程，但不会发出订单。

## 另请参阅

[策略设计器](using_visual_designer/diagram_panel.md)
