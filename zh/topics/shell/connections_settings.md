# 连接设置

S# Shell 的连接配置包括选择连接器和设置连接参数。共用的 Designer 指南介绍连接设置窗口的使用方法。

请参阅[连接设置](../designer/connections_settings.md)。

## 连接 Binance Futures Demo

对于[历史模拟](user_interface/emulation.md)，本地数据文件已经足够。在此示例中，Shell 连接到 Binance 演示服务器以下载交易品种目录和演示账户信息。

1. 在主窗口中，点击 **设置 → +**。在 **Binance** 部分找到 **加密货币** 并点击 **添加**。
2. 仅保留所需的行已启用。在右侧面板中，勾选**演示**复选框。窗口底部的相同链接可打开网站。切换模式会切换该复选框。
3. 在**部分**列表中，保留**期货**。如果已选择，移除现货、保证金和反向期货。在检查期间禁用自动连接。

![输入密钥前的模拟模式和合约市场设置](../../images/shell-binance-demo-00.png)

在视频包中，打开 **高级设置**。将 **模拟合约** 行与 [币安测试网地址](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info) 进行对比。在这些字段中，连接器仅接受服务器名称。

| 设置组 | 示例服务器 |
|---|---|
| WebSocket 地址 | `demo-fstream.binance.com` |
| 地址 | `demo-fapi.binance.com` |

![两个模拟合约地址和其他市场的独立设置行](../../images/shell-binance-servers-00.png)

返回 **基本设置**，并将 **键** 和 **秘密** 字段填写为一个演示账户中的密钥对。不要使用主账户的密钥。点击 **验证**，然后点击 **好的**。在演示模式下，记录数据是通过测试配置传输的。正常运行时，这些字段需要在 Shell 中填写。

### 在不下单的情况下测试连接

点击 **连接**。等待按钮变为 **断开连接**。在 **通用** 部分，检查交易品种和组合计数器。目录可能分批加载。将组合数量与原始值进行对比，因为连接前可能已存在用于测试的本地组合。

打开 **交易品种**，点击 **+**，在左侧的搜索框中输入 `BTCUSDT`。在匹配结果中，存在代码包含日期的合约。例如，选择精确代码 `BTCUSDT` 和交易场所 `BNBFT`。右侧表格显示了观察列表中包含的交易品种。

![BTCUSDT 合约搜索结果和市场代码](../../images/shell-binance-filter-00.png)

## 从 NuGet 添加连接器

在 [NuGet.org](https://www.nuget.org/) 搜索所需交易所或券商的连接器包。若包位于 StockSharp 的私有源，请将 `https://nuget.stocksharp.com/x/v3/index.json` 添加为 NuGet 包源并配置身份验证。[配置 NuGet](../api/setup.md)

在 Visual Studio 或 Rider 的 NuGet 包管理器中选择 `Shell.Avalonia` 项目和相应的包源，然后安装连接器包。以下命令会添加 Interactive Brokers 连接器并启动 Shell。请在 Shell 源码的根目录运行这些命令。 [Interactive Brokers 包](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

在 Shell 中打开 **连接设置**，单击 **+** 选择新连接器，然后填写连接参数。[连接器设置](connections_settings/connector_settings.md)

### 使用 Kraken 验证安装

在 **连接设置** 中，点击 **+** 并输入 `Kraken`。如果交易所已经存在于列表中，则无需再次将包添加到项目中。

如果搜索无结果，请检查通用列表 `Shell/common_connectors.props` 以及应用程序项目中的包引用。在我们的示例中，已在 `Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj` 文件的 `ItemGroup` 依赖项中添加了一行。

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

构建项目并启动更新后的应用程序。在验证的构建版本中，[StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) 已被恢复。具体版本取决于 `StockSharpVer` 属性以及包源中的可用版本。

![重新编译后连接器列表中的 Kraken](../../images/shell-kraken-filter-00.png)

高亮 **Kraken** 并点击 **添加**。所选适配器的参数将显示出来。此时可以点击 **取消**。该包将保留在应用程序中，且不会保存连接字符串。需要为该交易所单独提供凭证以验证对账户的访问权限。

![未填写凭据的 Kraken 连接设置](../../images/shell-kraken-setup-00.png)

### 检查当前运行的是哪个版本构建

在 `obj/project.assets.json` 中查找包名和版本。在运行的应用程序旁边，检查 `.deps.json` 文件中的相同依赖项。以 Kraken 为例，两个列表均显示 `StockSharp.Kraken/5.0.199`。然而，该库的属性显示为 `5.0.0`。

如果连接列表未发生变化，请验证程序和包目录中相同平台的启动路径、构建配置以及DLL校验和。若发现不一致，请在空文件夹中重新构建应用程序。适配器的存在性以及对账户的访问权限是分别进行检查的。
