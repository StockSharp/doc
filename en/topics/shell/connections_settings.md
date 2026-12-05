# Connections settings

Connection setup in S# Shell includes choosing connectors and configuring their connection parameters. The shared Designer guide below explains how to use the connection settings window.

See [Connections settings](../designer/connections_settings.md).

## Add a connector from NuGet

Find the package for your broker or exchange on [NuGet.org](https://www.nuget.org/). For packages in the private StockSharp feed, add `https://nuget.stocksharp.com/x/v3/index.json` as a NuGet source and configure authentication. [Set up NuGet](../api/setup.md)

In the NuGet package manager in Visual Studio or Rider, select the `Shell.Avalonia` project and the package source, then install the connector package. The commands below add the Interactive Brokers connector and run Shell. Run them from the root of the Shell source repository. [Interactive Brokers package](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

In Shell, open **Connections settings**, click **+**, and select the new connector. Fill in its connection parameters. [Connector settings](connections_settings/connector_settings.md)
