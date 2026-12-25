# Debug a DLL in Visual Studio and Visual Studio Code

Visual Studio provides a mechanism for attaching to running processes using the Visual Studio debugger. The Visual Studio debugger is described in more detail in the documentation [Attach to running processes](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022). The debugging process will be demonstrated using the example of a strategy added in the section [Using DLL](../using_dll.md).

1. To attach to a process and start debugging a DLL strategy, it needs to be loaded into memory. The DLL is loaded into memory after [adding the strategy](../using_dll.md). Once the DLL is loaded into memory, you can attach to the process.

![Designer_Creation_Strategy_Dll_01](../../../../images/designer-creation-strategy-dll-01.png)

2. In Visual Studio, select **Debug -> Attach to Process**.

![Designer Debugging DLL cube using Visual Studio 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. In the **Attach to Process** dialog box, find the **Designer.exe** process in the **Available processes** list that you want to attach to.

![Designer Debugging DLL cube using Visual Studio 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

If the process is running under a different user account, you need to check the **Show processes from all users** checkbox.

4. It's important that the **Attach to** window specifies the code type that needs to be debugged. The default **Auto** parameter tries to determine the code type to be debugged, but it does not always correctly identify the code type. To manually set the code type, you need to do the following steps.

- In the Attach to field, click **Select**.
- In the **Select Code Type** dialog box, click the **Debug these code types** button and select the types for debugging.
- Click OK.

![Designer Debugging DLL cube using Visual Studio 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. Click the Attach button.

6. In Visual Studio, set breakpoints in the code. If the breakpoints are red and filled with red ![Designer Debugging DLL cube using Visual Studio 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png) (and Studio is in debugging mode), it means that the exact version of the DLL was loaded. If the breakpoints are red and filled with white ![Designer Debugging DLL cube using Visual Studio 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png) (and Studio is in debugging mode), it means that the wrong version of the DLL was loaded.

7. In the example, the breakpoint is set in the first line of the method **public void ProcessCandle(Candle candle)**. When the strategy runs in [Designer](../../../designer.md), as soon as candle values start being passed to the DLL, Visual Studio will stop at the breakpoint. From there, you can track the execution of the code:

![Designer Debugging DLL cube using Visual Studio 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING] 
> When the code is stopped under the debugger, all processes inside the **Designer** program are suspended. If the program is connected to real trading, then in the case of a long stop under the debugger, disconnections will occur.

## Attach from Visual Studio Code

Build the library with debug symbols. Open the source for that build and place its `.pdb` file next to the DLL. In Designer, load the [strategy from the library](../using_dll.md). In the editor, choose a managed debugger configuration for attaching to a process and enter the process ID of the running Designer instance.

1. Set a breakpoint on the executable line inside the order book handler and attach to the process. Verify that the debugger has loaded the symbols.
2. Run a local backtest. On pause, check `book.Bids[0]` and `book.Asks[0]`. In the first screenshot example, the prices are 305.23 and 305.25.
3. Step over the line with **F10**, press **F5** and compare the next snapshot. Remove the breakpoint and resume execution before detaching.

For this `netcoredbg` setup on Windows, use only Latin letters and digits in the path names leading to the debugger executable. If a breakpoint remains inactive, check the process, DLL path and matching symbol file first.

![Best bid and ask at a breakpoint](../../../../images/designer-debugger-depth.png)

## See Also

[Exporting Strategies](../../export_import/export.md)
