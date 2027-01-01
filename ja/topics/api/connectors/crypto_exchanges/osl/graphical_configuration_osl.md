# OSL のグラフィカル設定

すべての [S#](../../../../api.md) 製品では、接続のグラフィカル設定は [接続設定ウィンドウ](../../../graphical_user_interface/connection_settings_window.md) で行います。

接続設定で **OSL** を選択して接続します。`BTCUSD@OSL` を検索して板を開きます。

公開データを取得する場合は、両方の認証欄を空欄にします。OSL Global のプロファイルを読み込むと、その ID は保持されます。以前のキーは引き継がれません。

- `Key` - API キー。
- `Secret` - API シークレット。
- `IsProfessional` (PI) - 既定では `retailAvailable` が有効な取引可能ペアが表示されます。プロ投資家の口座では `PI` を有効にすると、`piAvailable` が有効なペアが表示されます。この設定で取引権限は付与されません。

## 関連項目

[コネクタ](../../../connectors.md)

[グラフィカル設定](../../graphical_configuration.md)

[独自コネクタの作成](../../creating_own_connector.md)

[設定の保存と読み込み](../../save_and_load_settings.md)
