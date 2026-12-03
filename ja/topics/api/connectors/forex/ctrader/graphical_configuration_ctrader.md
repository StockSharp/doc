# cTrader のグラフィカル設定

すべての StockSharp 製品では、グラフィカルな接続設定は [接続設定ウィンドウ](../../../graphical_user_interface/connection_settings_window.md) 画面フォームで行います。

![API GUI 設定 cTrader](../../../../../images/api-connector-ctrader-settings.png)

- **デモ** - デモ取引への接続。

OAuth 認証:

cTrader は OAuth 方式の認証のみを提供しています。

OAuth 認証プロセス:

1. "確認" ボタンをクリックすると、ウィンドウが開きます。

   ![OAuth 開始](../../../../../images/oauth-start.png)

2. "開始" をクリックすると、ユーザーはログインのために cTrader Web サイトへリダイレクトされます。cTrader Web サイトでは、StockSharp アプリケーションに取引操作へのアクセスを許可する必要があります。

   ![cTrader ログイン](../../../../../images/api-connector-ctrader-settings-2.png)

3. その後、StockSharp Web サイトへリダイレクトされ、プログラムは自動的にログインします。

## 関連項目

[コネクタ](../../../connectors.md)

[OAuth](../../oauth.md)

[グラフィカル設定](../../graphical_configuration.md)

[独自コネクタの作成](../../creating_own_connector.md)

[設定の保存と読み込み](../../save_and_load_settings.md)
