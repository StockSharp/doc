# 优化参数

可以对以下类型的策略参数执行优化：

- 数值（整数和小数）
- 从所选列表中选择交易品种和数据类型
- 时间（[TimeSpan](xref:System.TimeSpan)）
- 布尔值（真-假）
- [单位类型](../../api/strategies/unit_type.md)值

默认情况下，所有这些类型的参数都会显示在[优化器参数表](brute_force.md)中。如果需要从优化中排除某个参数，请按以下方式操作：

- 在[流程图](../strategies/using_visual_designer.md)中，选择所需的模块，打开其属性，切换到**高级设置**，取消勾选标志**参数**：

![Designer 优化 01](../../../images/designer-optimization-01.png)

- 对于[代码](../strategies/using_code.md)，在定义参数时编写相应代码，并修改 [CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize) 属性：

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// 关闭用于优化的参数
_long.CanOptimize = false;
```

更改可用的优化参数后，需要重新打开[优化面板](brute_force.md)。

## 定义要测试的值

仅启用必要的线条。对于时间段，设置 **从**、**至** 和 **步长**。对于交易品种或数据类型，从列表中选择值。如果数值边界相同，该参数将保持固定，并必须在每次运行中包含。

在20到30的范围内，步长为4时，得到的值为20、24和28。值30会自动被排除。当步长为零时，执行前应修正该行。检查每行中的选项数量是否与[回测总数](brute_force.md)一致。

![两条均线的周期范围和步长](../../../images/designer-parameter-range.png)
