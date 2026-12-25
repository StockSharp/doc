# Connections settings

Connection setup in S# Shell includes choosing connectors and configuring their connection parameters. The shared Designer guide below explains how to use the connection settings window.

See [Connections settings](../designer/connections_settings.md).

## Connect to Binance Futures Demo

For [historical emulation](user_interface/emulation.md), local data files are enough. In this example Shell connects to the Binance demo server to download the instrument catalog and demo account information.

1. In the main window, click **Settings → +**. Find **Binance** in the **Cryptocurrency** section and click **Add**.
2. Leave only the required row enabled. In the right panel, check the **Demo** checkbox. The identical link at the bottom of the window opens the website. Switching the mode toggles the checkbox.
3. In the **Sections** list, keep **Futures**. Remove Spot, Margin, and Inverse Futures if they were selected. For the duration of the check, disable automatic connection.

![Demo mode and futures market before entering any keys](../../images/shell-binance-demo-00.png)

In the video package, open **Advanced settings**. Compare the lines **Demo futures** with [Binance test network addresses](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info). In these fields, the connector accepts only the server name.

| Settings group | Example server |
|---|---|
| WebSocket addresses | `demo-fstream.binance.com` |
| Addresses | `demo-fapi.binance.com` |

![Two demo futures endpoints and separate rows for the other markets](../../images/shell-binance-servers-00.png)

Go back to **Basic settings** and fill in the **Key** and **Secret** fields with a pair from one demo account. Do not use keys from the main account. Click **Verify**, then **OK**. In the demo, data for recording was transmitted through a test profile. When running normally, these fields need to be filled in Shell.

### Test the connection without placing orders

Click **Connect**. Wait until the button changes to **Disconnect**. In the **Common** section, check the instrument and portfolio counters. The catalog may load in parts. Compare the number of portfolios with the original value, as a local portfolio for testing might have existed prior to connection.

Open **Securities**, click **+** and enter `BTCUSDT` in the search on the left. Among the matches there are contracts with a date in the code. For example, select the exact code `BTCUSDT` and the trading venue `BNBFT`. The right table shows the instruments included in the observation list.

![BTCUSDT futures search and venue code](../../images/shell-binance-filter-00.png)

## Add a connector from NuGet

Find the package for your broker or exchange on [NuGet.org](https://www.nuget.org/). For packages in the private StockSharp feed, add `https://nuget.stocksharp.com/x/v3/index.json` as a NuGet source and configure authentication. [Set up NuGet](../api/setup.md)

In the NuGet package manager in Visual Studio or Rider, select the `Shell.Avalonia` project and the package source, then install the connector package. The commands below add the Interactive Brokers connector and run Shell. Run them from the root of the Shell source repository. [Interactive Brokers package](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

In Shell, open **Connections settings**, click **+**, and select the new connector. Fill in its connection parameters. [Connector settings](connections_settings/connector_settings.md)

### Verify the installation with Kraken

In **Connection settings**, click **+** and enter `Kraken`. If the exchange is already in the list, there is no need to add the package to the project again.

If the search returns nothing, check the general list `Shell/common_connectors.props` and references to packages in the application project. In our example, in `Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj`, a line has been added to the `ItemGroup` with dependencies.

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

Build the project and start the updated application. In the verified build, [StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) has been restored. The specific version depends on the `StockSharpVer` property and the available versions in the package source.

![Kraken in the connector list after rebuilding](../../images/shell-kraken-filter-00.png)

Highlight **Kraken** and click **Add**. The parameters of the selected adapter will appear. At this stage, you can click **Cancel**. The package remains in the application, and the connection string is not saved. Separate credentials specific to this trading venue are required to verify access to the account.

![Kraken connection settings without credentials](../../images/shell-kraken-setup-00.png)

### Check which build is running

In `obj/project.assets.json` find the package name and version. Next to the running application, check the same dependency in the `.deps.json` file. In the example for Kraken, both lists show `StockSharp.Kraken/5.0.199`. However, the library's properties display `5.0.0`.

If the list of connections has not changed, verify the startup path, build configuration, and DLL checksum in the program and package directory for the same platform. If discrepancies are found, rebuild the application in an empty folder. The presence of an adapter in the list and access to the account are checked separately.
