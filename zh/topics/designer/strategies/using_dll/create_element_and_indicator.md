# 创建模块和指标

从 DLL 程序集创建模块或指标的流程与通过代码创建的流程类似（参阅创建[模块](../using_code/csharp/creating_your_own_cube.md)和[指标](../using_code/csharp/create_own_indicator.md)），区别仅在于选择内容的阶段。与添加 [DLL 策略](../using_dll.md)时相同，如果连接的 DLL 中包含模块或指标，则可以选择对应的模块类型或指标类型：

![创建模块和指标 00 (1)](../../../../images/designer-import-element-00.png)

以指标示例为例，需添加程序集 `StockSharp.Algo.Indicators.dll`。指标的基类是 [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator)。

![创建模块和指标 00 (2)](../../../../images/designer-import-indicator-00.png)

创建模块时，需要添加 NuGet 包 [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) 才能编译代码。所有模块的基类 [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement) 位于该包中。

将连接的模块或指标添加到策略图时，请按照[模块](../using_code/csharp/creating_your_own_cube.md)或[指标](../using_code/csharp/create_own_indicator.md)章节中的步骤操作。

## 一个程序集包含两种类型

示例库 `ChartTools.dll` 包含自定义元素 `CandleSplit` 和指标 `CloseSpan`。添加 **自定义元素** 时，选择第一种类型；添加 **指标** 时，请指定相同的 DLL 并选择第二种类型。列表会显示适合您所添加项目的类型。

在面板中，通过保存的配置名称搜索元素，例如 `ChartTools`。在**指标**模块中，找到 **类型** 下的 `CloseSpan` 属性。将相同的K线应用于两种场景。在教程中，第三根K线的实体部分等于0.02。当阈值为0.2时，触发小值分支；当阈值为0.02时，触发大值分支。两种情况下，三根收盘价的范围均为0.10。

![方案参数中自定义库模块的阈值](../../../../images/designer-library-block.png)

## 另请参阅

[使用 Visual Studio 调试 DLL 模块](debug_dll_in_visual_studio.md)
