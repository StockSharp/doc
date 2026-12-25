# Optimization Parameters

Optimization is performed on strategy parameters that have the following types:

- Numerical (integer and fractional)
- instrument and data type from the selected list
- Time ([TimeSpan](xref:System.TimeSpan))
- Boolean value (True-False)
- [Unit](../../api/strategies/unit_type.md) value

By default, all parameters with these types appear in the [optimizer parameters table](brute_force.md). To exclude a parameter from optimization:

- In case of [diagram](../strategies/using_visual_designer.md), select the required block, open its properties, switch to **Advanced settings** and uncheck the flag **Parameters**:

![Designer Optimization 01](../../../images/designer-optimization-01.png)

- In the case of [code](../strategies/using_code.md), you need to write code when defining a parameter and change the [CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize) property:

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// turn off param for optimization
_long.CanOptimize = false;
```

After changing the available optimization parameters, reopen the [optimization panel](brute_force.md).

## Define the values to test

Enable only necessary lines. For the period, set **From**, **To**, and **Step**. For the instrument or data type, select values from the list. If numerical boundaries are identical, the parameter remains fixed and must be included in each run.

For the range from 20 to 30 with a step of 4, the values obtained are 20, 24, and 28. The value 30 is automatically not included. Correct the line before execution when the step is zero. Verify the number of options in each line against [the total number of backtests](brute_force.md).

![Period ranges and step size for both moving averages](../../../images/designer-parameter-range.png)
