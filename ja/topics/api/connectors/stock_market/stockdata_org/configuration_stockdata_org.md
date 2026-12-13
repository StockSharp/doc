# コネクタ設定: StockData.org

[アカウントを作成](https://stocksharp.com/s/idsFwJEs/)

StockData.org に接続する前に、次のアダプタープロパティを設定します。この一覧は [StockDataOrgMessageAdapter](xref:StockSharp.StockDataOrg.StockDataOrgMessageAdapter) の実装で確認されています。

## 基本設定

接続エディターでは、これらの設定が最初に表示されます。

- `Token` (`SecureString`)
- `Address` (`Uri`)

## 詳細設定

これらのプロパティは、エンドポイント、フィルター、制限値、およびプロバイダー固有のその他の動作を制御します。

- `ExtendedHours` (`bool`)
- `AdjustedIntraday` (`bool`)
- `NewsLanguage` (`string`)
- `NewsPageSize` (`int`)
- `MaxRequests` (`int`)
- `QuoteTimeZoneId` (`string`)

## 関連項目

[グラフィカル設定](graphical_configuration_stockdata_org.md)

[アダプターの初期化](adapter_initialization_stockdata_org.md)
