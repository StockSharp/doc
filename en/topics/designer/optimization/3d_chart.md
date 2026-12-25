# Three-dimensional report

Optimization results can be viewed as a 3D chart. To do this, in the results panel, you need to switch the tab to Chart:

![Designer Optimization Chart 00](../../../images/designer-optimization-chart-00.png)

The chart can display in a 3-dimensional projection, meaning it can only accommodate 3 dimensions. Therefore, if the optimization is conducted over 4 or more parameters, to view the results, you need to change the dimensions for X and Y.

The dimension for Z must always be numerical, unlike X and Y, where dimensions can be, for example, by [instruments](portfolio_optimization.md).

## How to read one point

Select two moving averages for X and Y periods. Match the point coordinates with a row in the table. Change only the Z-axis indicator. In the example, for the pair 15 and 30, the net profit is 0.36, the maximum profit is 0.51, and the maximum drawdown is 0.16. Numerical values of the axes are arranged by magnitude, independently of row sorting.

Hold the left mouse button and drag to rotate the surface. Scroll to zoom and press **Home** to restore the initial view. The same parameter pair returned −0.32 the next day. To test how well the result holds up, keep the parameters fixed on the validation period.

![Net profit surface for two moving average periods](../../../images/designer-optimization-surface.png)
