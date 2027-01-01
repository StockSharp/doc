# OSL コネクタ設定

公開データを取得する場合は、両方の認証欄を空欄にします。OSL Global のプロファイルを読み込むと、その ID は保持されます。以前のキーは引き継がれません。

## 接続パラメーター

- `Key` - API キー。
- `Secret` - API シークレット。
- `IsProfessional` (PI) - 既定では `retailAvailable` が有効な取引可能ペアが表示されます。プロ投資家の口座では `PI` を有効にすると、`piAvailable` が有効なペアが表示されます。この設定で取引権限は付与されません。

OSL は一般の個人投資家に取引 API を提供していません。口座の操作には OSL Hong Kong 発行の認証情報が必要です。指値注文と成行注文には `SPOT_TRADE` 権限が必要です。数量は基軸資産の単位で指定します。

## 公式 API ドキュメント

- [API の利用条件](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [リアルタイムデータ (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
