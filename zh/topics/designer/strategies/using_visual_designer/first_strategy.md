# 第一个策略

要创建策略图和复合元素，并使用历史数据测试所得到的策略，可以参考移动平均线（SMA）策略示例。通过该示例，可以完成从策略创建到测试和调试的整个流程。移动平均线（SMA）策略位于 **策略图** 面板的 **回测** 文件夹中。

1. 按照[代码使用](../using_code.md)中的说明，使用模块创建新策略。可以在 **通用** 选项卡中单击 **添加** ![Designer 线路面板 01](../../../../images/designer-panel-circuits-01.png) 按钮，然后选择 **策略**。也可以在 **策略图面板** 中右键单击 **回测** 文件夹，再在下拉菜单中单击 **添加** ![Designer 线路面板 01](../../../../images/designer-panel-circuits-01.png) 按钮。

![Designer 创建策略 00](../../../../images/designer-creation-of-strategy-00.png)

在 **策略图** 面板的 **回测** 文件夹中单击 **添加** ![Designer 线路面板 01](../../../../images/designer-panel-circuits-01.png) 按钮后，会出现一个新策略。工作区中会打开一个新的策略选项卡，切换到该选项卡时，功能区会自动打开 **回测** 选项卡。可以通过 **策略图** 面板上下文菜单中的 **重命名** 项修改策略名称，并直接在该面板的 **描述** 列中输入简短说明。

![Designer 创建策略 01](../../../../images/designer-creation-of-strategy-01.png)

2. 在策略图选项卡中打开**调色板**和**元素参数**。如果面板收起在边缘，先单击侧边选项卡，再单击面板标题栏中的图钉，使其保持打开。

   ![固定策略图面板](../../../../images/designer-algorithm-creation-of-elements-13.png)

![Designer 算法创建方块 00](../../../../images/designer-algorithm-creation-of-elements-00.png)

3. 移动平均线（SMA）策略的基本原理如下：

- 使用两个计算周期不同的移动平均线：长期 SMA 和短期 SMA。在本示例中，长期 SMA 的 [指标](elements/common/indicator.md) 模块名为 **长期 SMA**，周期为 80 根K线；短期 SMA 模块名为 **短期 SMA**，周期为 10 根K线。
- 当短期移动平均线从下向上穿过长期移动平均线时，建立多头持仓。
- 当短期移动平均线从上向下穿过长期移动平均线时，建立空头持仓。
- 收到开仓信号时，如果当前存在相反方向的持仓，则反转持仓。

4. 所有策略都需要用于成交的交易品种和投资组合。应从 **元素面板** 将它们添加到 **设计器** 面板。本示例中，类型为 **交易品种** 的 [变量](elements/data_sources/variable.md) 模块命名为 **交易品种**，类型为 **投资组合** 的 [变量](elements/data_sources/variable.md) 模块命名为 **投资组合**。**交易品种** 和 **投资组合** 模块默认已选中 **参数** 复选框，该复选框位于模块的高级设置中（**元素参数** 面板上的 **高级设置** 链接）。选中后，模块会从策略设置中获取值。如果未选中，则需要手动输入交易品种和投资组合的值。如果将 [变量](elements/data_sources/variable.md) 模块的 **值** 字段留空，同时也未选中 **参数** 复选框，测试策略时会报告 [变量](elements/data_sources/variable.md) 模块的值未设置。

![Designer 算法创建方块 01](../../../../images/designer-algorithm-creation-of-elements-01.png)

如果策略需要使用多个交易品种或投资组合，则应为每个模块取消选中 **参数** 复选框，并设置相应的交易品种或投资组合值。

![Designer 算法创建方块 02](../../../../images/designer-algorithm-creation-of-elements-02.png)

![Designer 算法创建方块 03](../../../../images/designer-algorithm-creation-of-elements-03.png)

5. 添加交易品种和投资组合后，添加两个 [指标](elements/common/indicator.md) 模块并选择 SMA 类型。将第一个命名为 **长期 SMA**，周期设置为 80 根K线；将第二个命名为 **短期 SMA**，周期设置为 10 根K线。

![Designer 算法创建方块 04](../../../../images/designer-algorithm-creation-of-elements-04.png)

6. 指标需要接收K线序列才能工作。为此，需要创建 [K线](elements/data_sources/candles.md) 模块。本示例仅使用时间周期为 5 分钟的已完成K线。

![Designer 算法创建方块 05](../../../../images/designer-algorithm-creation-of-elements-05.png)

7. 添加指标后，需要添加两个用于判断指标交叉的模块，即复合元素中的 [交叉](elements/common/crossing.md) 模块。第一个模块命名为 **上穿**，用于判断自下而上的交叉。将 **短期 SMA** 指标传入模块的上方输入端，将 **长期 SMA** 指标传入下方输入端。将 CurrComparison 运算符设置为“大于”，将 PrevComparison 运算符设置为“小于或等于”。第二个模块命名为 **下穿**，用于判断自上而下的交叉。将 **短期 SMA** 指标传入模块的上方输入端，将 **长期 SMA** 指标传入下方输入端。将 CurrComparison 运算符设置为“小于”，将 PrevComparison 运算符设置为“大于或等于”。

![Designer 算法创建方块 06](../../../../images/designer-algorithm-creation-of-elements-06.png)

8. 为了直观显示K线、指标和成交，应添加 [图表](elements/common/chart.md)。在 [图表](elements/common/chart.md) 中添加K线、两个指标和成交等显示元素。

![Designer 算法创建方块 07](../../../../images/designer-algorithm-creation-of-elements-07.png)

9. 使用策略的 **成交** 模块作为图表中成交数据的来源。本示例将其命名为 **策略成交**。

![Designer 算法创建方块 08](../../../../images/designer-algorithm-creation-of-elements-08.png)

10. 添加两个[注册订单](elements/orders/register.md)模块来建立持仓。第一个模块用于通过市价订单买入，其输入端接收 **交易品种**、来自 **上穿** 交叉模块的开仓信号、**投资组合** 和订单数量。第二个模块用于通过市价订单卖出，其输入端接收 **交易品种**、来自 **下穿** 交叉模块的开仓信号、**投资组合** 和订单数量。

![Designer 算法创建方块 09](../../../../images/designer-algorithm-creation-of-elements-09.png)

11. 使用连接线（[连接线](lines.md)）连接上述元素后，就得到了一个尚未考虑策略当前持仓的策略图。在这种情况下，策略可能累积过多手数。

![Designer 算法创建方块 10](../../../../images/designer-algorithm-creation-of-elements-10.png)

要控制持仓，需要添加 [持仓](elements/positions/current.md) 模块，并将 **交易品种** 和 **投资组合** 传入其输入端。

![Designer 算法创建方块 11](../../../../images/designer-algorithm-creation-of-elements-11.png)

可以使用 [获取当前持仓](schema_samples/get_current_position.md) 章节中介绍的现成策略图来处理当前持仓。该策略图会计算注册订单时所需的实际数量；如果需要反转持仓，则会给出当前持仓数量的两倍。

12. 最终完成的策略如下所示：

![Designer 算法创建方块 12](../../../../images/designer-algorithm-creation-of-elements-12.png)

## 用一个信号平仓或反向开仓

保持信号源不变，进行两次初始仓位为零的回测。开仓一个单位的多头头寸。当下一个反向信号出现时，比较两个条件下的[修改仓位](elements/positions/modify.md)模块。

| 条件 | 销售量 | 新仓位 |
|---|---:|---:|
| 平仓 | 1 | 0 |
| 反向 | 2 | −1 |

当从+2反转到-2时，卖方成交量为4。为了验证，查看实际成交的头寸。在重新进入之前，检查[活跃订单](elements/positions/current.md)。

![交易指令设置中的持仓变更条件](../../../../images/designer-exit-condition.png)

## 推荐内容

[复合元素](composite_elements.md)
