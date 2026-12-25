# 接続設定

S# Shell の接続設定では、コネクターの選択と接続パラメーターの設定を行います。共通の Designer ガイドで接続設定ウィンドウの使い方を説明しています。

[接続設定](../designer/connections_settings.md)を参照してください。

## Binance Futures Demo への接続

[歴史的エミュレーション](user_interface/emulation.md)については、ローカルデータファイルで十分です。この例では、ShellがBinanceのデモサーバーに接続して銘柄カタログおよびデモアカウント情報のダウンロードを行います。

1. メインウィンドウで **設定 → +** をクリックします。**Binance** セクションで **暗号通貨** を見つけ、**追加** をクリックします。
2. 必要な行のみを有効にしてください。右側のパネルで**デモ**のチェックボックスを確認してください。ウィンドウの下部にある同じリンクはウェブサイトを開きます。モードの切り替えによりチェックボックスが切り替わります。
3. **セクション** リストにおいて、**先物** を保持してください。Spot、Margin、およびInverse Futuresが選択されている場合は削除してください。チェック期間中、自動接続を無効にします。

![キー入力前のデモモードと先物市場の設定](../../images/shell-binance-demo-00.png)

ビデオパッケージで **詳細設定** を開きます。**デモ先物** と [Binance テストネットのアドレス](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info) を比較してください。これらのフィールドでは、コネクターはサーバー名のみを受け付けています。

| 設定グループ | 例サーバー |
|---|---|
| WebSocket アドレス | `demo-fstream.binance.com` |
| アドレス | `demo-fapi.binance.com` |

![デモ先物の接続先2件と他市場の設定行](../../images/shell-binance-servers-00.png)

**基本設定**に戻って、**キー**および**秘密**フィールドにデモ口座のペアを入力してください。メイン口座のキーを使用しないでください。**確認**をクリックし、その後**OK**をクリックしてください。デモ環境では、記録用データはテストプロファイルを通じて送信されています。通常の運用時には、これらのフィールドにShellで入力する必要があります。

### 注文を出すことなく接続をテストする

**接続する**をクリックしてください。ボタンが**切断する**に変わるまで待機してください。**共通**セクションで銘柄とポータフォリオのカウンターを確認してください。カタログは部分的に読み込まれる場合があります。ポータフォリオの数を元の値と比較してください。接続前にローカルでテスト用のポータフォリオが存在していた可能性があるためです。

**銘柄**を開く、**+** をクリックし、左側の検索欄に `BTCUSDT` を入力する。検索結果にはコードに日付が含まれる契約が含まれている。たとえば、正確なコード `BTCUSDT` と取引所 `BNBFT` を選択する。右側のテーブルは観測リストに含まれる銘柄を表示している。

![BTCUSDT 先物の検索と市場コード](../../images/shell-binance-filter-00.png)

## NuGet からコネクターを追加する

取引所や証券会社のコネクターパッケージを [NuGet.org](https://www.nuget.org/) で検索します。StockSharp のプライベートフィードにあるパッケージを使う場合は、NuGet のパッケージソースに `https://nuget.stocksharp.com/x/v3/index.json` を追加し、認証を設定します。[NuGet の設定](../api/setup.md)

Visual Studio または Rider の NuGet パッケージマネージャーで `Shell.Avalonia` プロジェクトとパッケージソースを選び、コネクターをインストールします。以下のコマンドは Interactive Brokers のコネクターを追加して Shell を起動します。Shell のソースコードのルートディレクトリで実行します。 [Interactive Brokers のパッケージ](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Shell の **接続設定** を開き、**+** を押して新しいコネクターを選択し、接続パラメーターを入力します。[コネクターの設定](connections_settings/connector_settings.md)

### Krakenでインストールを確認する

**接続設定**で **+** をクリックし、`Kraken` を入力してください。取引所がすでにリストに含まれている場合は、プロジェクトにパッケージを再度追加する必要はありません。

検索結果が何も返されない場合は、一般的なリスト `Shell/common_connectors.props` およびアプリケーションプロジェクト内のパッケージへの参照を確認してください。例では、`Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj` において、`ItemGroup` に依存関係が追加された行があります。

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

プロジェクトをビルドし、更新されたアプリケーションを開始してください。検証済みのビルドでは、[StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) が復元されています。特定のバージョンは `StockSharpVer` プロパティとパッケージソースにある可用バージョンに依存します。

![再ビルド後のコネクター一覧にある Kraken](../../images/shell-kraken-filter-00.png)

**Kraken** をハイライトし、**追加** をクリックしてください。選択したアダプタのパラメータが表示されます。この段階で **キャンセル** をクリックできます。パッケージはアプリケーションに残り、接続文字列は保存されません。この取引所に特有の認証情報が必要です。

![認証情報を入力する前の Kraken 接続設定](../../images/shell-kraken-setup-00.png)

### 実行中のビルドを確認する

`obj/project.assets.json` にパッケージ名とバージョンを確認します。実行中のアプリケーションの横に、同じ依存関係を `.deps.json` ファイルでチェックします。例としてクレイン（Kraken）の場合、どちらのリストにも `StockSharp.Kraken/5.0.199` が表示されていますが、ライブラリのプロパティには `5.0.0` が表示されています。

接続リストが変更されていない場合、プログラムおよびパッケージディレクトリ内の同じプラットフォームでのスタートパス、ビルド設定、DLLチェックサムを確認してください。不一致が見つかった場合は、空のフォルダ内にアプリケーションを再構築してください。アダプタの存在とアカウントへのアクセスは別々に確認されます。
