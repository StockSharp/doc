# 连接设置

S# Shell 的连接配置包括选择连接器和设置连接参数。共用的 Designer 指南介绍连接设置窗口的使用方法。

请参阅[连接设置](../designer/connections_settings.md)。

## 从 NuGet 添加连接器

在 [NuGet.org](https://www.nuget.org/) 搜索所需交易所或券商的连接器包。若包位于 StockSharp 的私有源，请将 `https://nuget.stocksharp.com/x/v3/index.json` 添加为 NuGet 包源并配置身份验证。[配置 NuGet](../api/setup.md)

在 Visual Studio 或 Rider 的 NuGet 包管理器中选择 `Shell.Avalonia` 项目和相应的包源，然后安装连接器包。以下命令会添加 Interactive Brokers 连接器并启动 Shell。请在 Shell 源码的根目录运行这些命令。 [Interactive Brokers 包](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

在 Shell 中打开 **连接设置**，单击 **+** 选择新连接器，然后填写连接参数。[连接器设置](connections_settings/connector_settings.md)
