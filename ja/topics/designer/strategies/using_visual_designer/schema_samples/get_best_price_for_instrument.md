# 銘柄の最良価格を取得する

このスキーマは選択した銘柄の最良買い気配を読み取ります。

![Designer ツールで最良レートを取得 00](../../../../../images/designer_get_best_quote_for_instrument_00.png)

銘柄の入力を接続しない場合、[板情報](../elements/market_depths/order_book.md) キューブはストラテジーで選んだ銘柄の更新を受け取ります。その出力を [コンバーター](../elements/converters/converter.md) に接続します。

コンバーターの型を **板情報** に設定します。**プロパティ** を開いて `BestBid.Price` と入力し、**適用** をクリックします。買い注文のある更新ごとに最良買い気配の価格が出力されます。

## 推奨コンテンツ

[現在ポジションを取得する](get_current_position.md)
