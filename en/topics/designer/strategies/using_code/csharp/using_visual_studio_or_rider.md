# Working in an external editor

You can develop a strategy in Visual Studio, Rider, or Visual Studio Code. Choose the method of change propagation to Designer.

- **Original file.** Select **Common → Import → Strategy** and open the `.cs` file. Designer will save its own copy. The external project build will not automatically update it.
- **Build.** [Import the DLL](../../using_dll.md) and select the required type. To rebuild, stop the calculation, update the file at the same path, and verify its parameters in the [DLL panel](../../using_dll/dll_panel.md).

## Compare two versions

In the first version, set the source order book to `Book A`. Change the line in the external editor to `Book B` and rebuild the project. In the already imported source, the first name will remain. Import the modified source separately and rename the new card. Switching between them, verify the source name and identical prices on a single snapshot.

Verify the target .NET version and project references against the installed assemblies. If a compilation error `CS0012` occurs, check the name of the missing dependency in the compiler message. In this example, the project requires a reference to `StockSharp.Reporting.dll`.

![Two names for the order book source in the external editor](../../../../../images/designer-external-editor.png)
