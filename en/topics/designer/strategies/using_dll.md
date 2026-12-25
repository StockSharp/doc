# Using DLL

## How to install and update the assembly

In **Common → Import → Strategy**, select **DLL**. Specify the file and the specific strategy type from the list. Verify the path and modification time. Add required libraries of compatible versions. Only load assemblies whose origin you know.

Stop the run and replace the DLL at the same path. In the `DepthLab` example, rebuilding changes the source name from `Book A` to `Book B`. Check the result using the same order book snapshot before and after restarting Designer. To keep an editable copy, save the diagram or source code when [exporting](../export_import/export.md).

![Strategy library path, version and selected type](../../../images/designer-dll-metadata.png)

Using ready-made DLLs is familiar to those who want to work continuously in **Visual Studio** and **JetBrains Rider** environments. This approach offers several advantages over writing [code](using_code.md) inside **Designer**:

- Enhanced code editor compared to the built-in editor inside **Designer**.
- Recompiling code automatically updates content inside **Designer**.
- Possibility to split code into several files (in the case of the [code](using_code.md) approach, only OneFile-OneStrategy variant is possible).
- Using the [debugger](using_dll/debug_dll_in_visual_studio.md).

### Creating a Project in Visual Studio

1. To create a strategy in **Visual Studio**, you need to create a project:

![Designer Creating a DLL cube in Visual Studio 00](../../../images/designer-creating-dll-element-in-visual-studio-00.png)

2. Next, you need to write the strategy code. For a quick start, you can copy the SmaStrategy code, which is created as a template in [strategy from code](using_code/csharp/first_strategy.md):

![Designer Creating a DLL cube in Visual Studio 03](../../../images/designer-creating-dll-element-in-visual-studio-03.png)

3. To compile the code, include the NuGet package [StockSharp.Algo](https://www.nuget.org/packages/stocksharp.algo), which contains the base class for all strategies: [Strategy](xref:StockSharp.Algo.Strategies.Strategy).

![Designer Creating a DLL cube in Visual Studio 04](../../../images/designer-creating-dll-element-in-visual-studio-04.png)

If the strategy uses charting interfaces, include the NuGet package [StockSharp.Charting.Interfaces](https://www.nuget.org/packages/stockSharp.charting.interfaces). These interfaces do not contain the actual chart logic and are needed only to compile the code. When the strategy runs in **Designer**, real chart rendering happens through these interfaces.

4. After creating the strategy, the project needs to be built by pressing **Build Solution** in the **Build** tab.

![Designer Creating a DLL cube in Visual Studio 01](../../../images/designer-creating-dll-element-in-visual-studio-01.png)

5. In Visual Studio by default, the project is built into the …\\bin\\Debug\\net10.0 folder.

![Designer Creating a DLL cube in Visual Studio 02](../../../images/designer-creating-dll-element-in-visual-studio-02.png)

### Adding DLL to Designer

1. Adding a strategy from a DLL is similar to creating a strategy from [code](using_code.md). But at the content type definition stage, you need to choose **DLL**:

![Designer_Creation_Strategy_Dll_00](../../../images/designer-creation-strategy-dll-00.png)

2. In the window, you need to specify the path to the assembly (must be compatible with .NET 10), and choose the type. The latter is necessary because one DLL can contain several strategies (or [cubes with indicators](using_dll/create_element_and_indicator.md)). After clicking **OK**, the strategy will be added to the **Scheme** panel and is ready for use:

![Designer_Creation_Strategy_Dll_01](../../../images/designer-creation-strategy-dll-01.png)

3. Launching the strategy on [backtest](../backtesting/user_interface.md), on [live](../live_execution/getting_started.md), and other operations - works similarly to strategy from diagrams and code:

![Designer_Creation_Strategy_Dll_02](../../../images/designer-creation-strategy-dll-02.png)
