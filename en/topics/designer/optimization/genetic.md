# Genetics

The **Designer** supports optimization both by the [brute force method](brute_force.md) and based on genetic algorithms. Genetic optimization significantly speeds up the process of finding optimal parameters.

To enable **Genetic** optimization, you need to:

- switch the mode:

  ![Designer_Optimization_Genetic_00](../../../images/designer-optimization-genetic-00.png)

- set the optimization parameters:

  ![Designer_Optimization_Genetic_01](../../../images/designer-optimization-genetic-01.png)

- as the target function (Fitness), you can specify an extended formula:

  ![Designer_Optimization_Genetic_02](../../../images/designer-optimization-genetic-02.png)

  For example, make calculations not only by **Profit** but also relative to its **Maximum Drawdown**. Available mathematical functions are similar to the [Formula](../strategies/using_visual_designer/elements/common/formula.md) block.

> [!TIP]
> Optimization through genetics is not deterministic. Therefore, determining the exact number of iterations and, consequently, the necessary total time is impossible, unlike [brute-force search](brute_force.md).

## Comparison with exhaustive search

For the same nine pairs, assign a rating as net profit after deducting the absolute maximum drawdown. For pair 10 and 30, a result of 0.16 with a drawdown of 0.25 yields a rating of −0.09. When comparing two backtests, evaluate both coordinates of the pair.

The search tests a subset of parameter combinations. Neither of the two practice runs tried the pair 15 and 30, which had the highest net profit in the [exhaustive search](brute_force.md). For a small grid, try every combination. Reserve a separate period for testing on other dates.

![Genetic search settings and fitness expression](../../../images/designer-genetic-score.png)
