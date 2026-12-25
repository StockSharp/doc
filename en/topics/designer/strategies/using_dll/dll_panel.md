# DLL Panel

The DLL panel displays the meta-information of a .NET assembly:

![Designer_Panel_DLL](../../../../images/designer-panel-dll-00.png)

In the panel, you can see the file modification time, its version, and path. The modification time is the easiest way to determine which assembly version is being used by **Designer**.

When recompiling the assembly through an [external program](create_element_and_indicator.md), the metadata will be automatically updated

## How to distinguish two assemblies

The version number may remain unchanged during recompilation. Verify the full path, modification time, type, and attribute from the source code itself, for example, the order book source name. If the original project outputs DLLs to a different folder, the panel will continue to monitor the previously selected file. See [assembly connection](../using_dll.md).
