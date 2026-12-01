# Binance Futures Demo でストラテジーを実行する

`Sample candles` スキームは、Binance Futures Demo の BTCUSDT の5分足を表示します。この例で、接続、ストラテジーの開始、チャート操作、停止を確認できます。

1. [接続設定](../connections_settings.md)で [Binance](../../api/connectors/crypto_exchanges/binance.md) を追加します。デモモードを有効にし、Futures セクションを選択して、デモ口座の API キーとシークレットを入力して接続します。
2. **バックテスト** フォルダーで `Sample candles` を右クリックし、**ライブ** を選択します。Designer が取引用のコピーを新しいタブで開きます。

   ![サンプルストラテジーのコンテキストメニューのライブコマンド](../../../images/designer_example_of_live_trading_00.png)

3. リボンの **ライブ** タブで、**ポートフォリオ** にデモ口座を、**銘柄** に BTCUSDT を指定します。

   ![BTCUSDT とスタートボタンを表示したライブタブ](../../../images/designer_example_of_live_trading_01.png)

4. **スタート** を押し、**チャート** を開きます。Designer が取引所から BTCUSDT の5分足を読み込みます。

   ![ストラテジーのチャートに表示された BTCUSDT の5分足](../../../images/designer_example_of_live_trading_02.png)

5. チャート上でマウスホイールを回して、履歴の一部を拡大します。

   ![実行中のストラテジーのチャートを拡大した状態](../../../images/designer_example_of_live_trading_03.png)

6. **停止** を押します。ストラテジーが停止すると、**スタート** が再び使用できます。

   ![停止後のサンプルストラテジー](../../../images/designer_example_of_live_trading_04.png)

## 関連項目

[ライブ取引のインターフェイス](user_interface.md)
