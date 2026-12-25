# Creating a Cube and Indicator

The algorithm for creating a cube or indicator from a DLL assembly is similar to the process from code (see the creation of a [cube](../using_code/csharp/creating_your_own_cube.md) and [indicator](../using_code/csharp/create_own_indicator.md)) except for the content selection stage. Similarly, when adding a [strategy from DLL](../using_dll.md), you can choose both the cube type and the indicator type if they are created in the connected DLL:

![Designer_Import_Element_00](../../../../images/designer-import-element-00.png)

For the indicator example, add the assembly `StockSharp.Algo.Indicators.dll`. The base class for indicators is [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator).

![Designer_Import_Indicator_00](../../../../images/designer-import-indicator-00.png)

When creating a cube, include the NuGet package [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) to compile the code. It contains the base class for all cubes: [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement).

When adding connected cubes or indicators to the diagram, you need to follow the steps described in the sections for a [cube](../using_code/csharp/creating_your_own_cube.md) or [indicator](../using_code/csharp/create_own_indicator.md).

## One assembly with two types

The sample library `ChartTools.dll` contains the custom element `CandleSplit` and the indicator `CloseSpan`. When adding a **Custom element**, select the first type. When adding an **Indicator**, specify the same DLL and select the second type. The list shows the types appropriate to the item you are adding.

In the palette, search for an element by the name of a saved configuration, for example `ChartTools`. In the **Indicator** block, find the `CloseSpan` property under **Type**. Apply the same candle to both scenarios. In the tutorial, the body of the third candle equals 0.02. When the threshold is 0.2, the branch for small values triggers. When the threshold is 0.02, the branch for large values triggers. The range of three closing prices is 0.10 in both cases.

![Threshold for a custom library block in the diagram settings](../../../../images/designer-library-block.png)

## See Also

[Debugging a DLL Cube with Visual Studio](debug_dll_in_visual_studio.md)
