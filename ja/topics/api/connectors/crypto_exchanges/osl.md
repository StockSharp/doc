# OSL

**OSL** コネクタは OSL Hong Kong ProTrade の現物市場に接続します。`BTCUSD@OSL` または `BTCHKD@OSL` を選択すると、API キーなしで公開データを確認できます。

気配値、約定履歴、売買それぞれ最大 15 本の板のスナップショットは WebSocket で受信します。銘柄とローソク足の取得、発注、注文の取消には REST を使用します。残高の変動、注文状況、口座の約定情報は WebSocket で配信されます。

OSL は一般の個人投資家に取引 API を提供していません。口座の操作には OSL Hong Kong 発行の認証情報が必要です。指値注文と成行注文には `SPOT_TRADE` 権限が必要です。数量は基軸資産の単位で指定します。

## 関連項目

[コネクタ](../../connectors.md)

[グラフィカル設定](../graphical_configuration.md)

[設定の保存と読み込み](../save_and_load_settings.md)

[独自コネクタの作成](../creating_own_connector.md)

[注文](../../orders_management.md)

[新規注文の作成](../../orders_management/create_new_order.md)
