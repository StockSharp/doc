# Installing Shell

[Install and remove apps](../installer/install_and_remove_apps.md).

## How to verify the build

Launch Shell from the directory where you installed the application. Open **Emulation** and click the green **+** on the top panel. In the **Templates** window, check the last few rows. In the package with the built-in editor, after four pre-made strategies, C#, F# and Python are displayed.

![Shell templates with C# and Strategy.cs selected](../../images/shell-code-templates.png)

If you see only four pre-made strategies, check which executable file launches the shortcut. In earlier versions of these templates, such strategies were not available. To run the pre-built SMA, you only need a version without the editor. To work with debugging, you need a build with the editor.

## Running from source code

Open the root folder of the project in Visual Studio Code. In the terminal from this folder, run the commands for the Avalonia project. For building, the .NET 10 SDK is required.

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Check the diagrams in the running copy. Two copies of Shell may differ in saved connections, strategies, and quote paths. For [the first test on history](quick_start.md), a broker connection is not required.
