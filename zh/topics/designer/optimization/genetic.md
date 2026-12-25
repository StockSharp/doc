# 遗传算法

**Designer** 既支持[穷举优化](brute_force.md)，也支持基于遗传算法的优化。遗传算法优化可以显著加快寻找最优参数的过程。

要启用 **遗传算法** 优化，请执行以下操作：

- 切换优化模式：

  ![遗传算法 00](../../../images/designer-optimization-genetic-00.png)

- 设置优化参数：

  ![遗传算法 01](../../../images/designer-optimization-genetic-01.png)

- 可以为目标函数（Fitness）指定扩展公式：

  ![遗传算法 02](../../../images/designer-optimization-genetic-02.png)

  例如，不仅根据 **利润** 计算适应度，还可以将其与 **最大回撤** 结合计算。可用的数学函数与 [公式](../strategies/using_visual_designer/elements/common/formula.md) 模块类似。

> [!TIP]
> 遗传算法优化具有非确定性。因此，与[穷举搜索](brute_force.md)不同，无法预先确定准确的迭代次数，也无法准确估算所需总时间。

## 与穷举搜索的比较

对于相同的九组配对，按扣除绝对最大回撤后的净利润进行评分。对于第10组和第30组，净利润为0.16，回撤为0.25，评分为−0.09。在比较两个回测结果时，需评估配对的两个坐标值。

搜索只评估部分参数组合。两次示例运行都没有选中 15 和 30 这一组合，尽管它在[穷举搜索](brute_force.md)中取得了最高净利润。参数网格较小时，可以检查所有组合。请另留一段时间的数据，用于验证其他日期的表现。

![遗传搜索设置和适应度表达式](../../../images/designer-genetic-score.png)
