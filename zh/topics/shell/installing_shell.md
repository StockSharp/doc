# 安装 Shell

[安装和卸载应用程序](../installer/install_and_remove_apps.md)。

## 如何验证构建

从应用程序安装目录启动 Shell。打开 **模拟**，点击顶部面板上的绿色 **+**。在 **模板** 窗口中，检查最后几行。在内置编辑器的包中，四个预设策略之后，显示了 C#、F# 和 Python。

![选中 C# 和 Strategy.cs 的 Shell 模板](../../images/shell-code-templates.png)

如果你只看到四个预设策略，请检查是哪个可执行文件启动了快捷方式。在这些模板的早期版本中，这些策略并不可用。要运行预构建的SMA策略，只需要一个不包含编辑器的版本。要进行调试工作，则需要包含编辑器的版本。

## 从源代码运行

在 Visual Studio Code 中打开项目的根文件夹。从该文件夹的终端中运行 Avalonia 项目的命令。构建需要 .NET 10 SDK。

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

检查运行副本中的流程图。两个 Shell 副本在保存的连接、策略和行情路径上可能有所不同。对于 [历史数据的第一次测试](quick_start.md)，无需Broker连接。
