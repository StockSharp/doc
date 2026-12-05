# 接続設定

S# Shell の接続設定では、コネクターの選択と接続パラメーターの設定を行います。共通の Designer ガイドで接続設定ウィンドウの使い方を説明しています。

[接続設定](../designer/connections_settings.md)を参照してください。

## NuGet からコネクターを追加する

取引所や証券会社のコネクターパッケージを [NuGet.org](https://www.nuget.org/) で検索します。StockSharp のプライベートフィードにあるパッケージを使う場合は、NuGet のパッケージソースに `https://nuget.stocksharp.com/x/v3/index.json` を追加し、認証を設定します。[NuGet の設定](../api/setup.md)

Visual Studio または Rider の NuGet パッケージマネージャーで `Shell.Avalonia` プロジェクトとパッケージソースを選び、コネクターをインストールします。以下のコマンドは Interactive Brokers のコネクターを追加して Shell を起動します。Shell のソースコードのルートディレクトリで実行します。 [Interactive Brokers のパッケージ](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Shell の **接続設定** を開き、**+** を押して新しいコネクターを選択し、接続パラメーターを入力します。[コネクターの設定](connections_settings/connector_settings.md)
