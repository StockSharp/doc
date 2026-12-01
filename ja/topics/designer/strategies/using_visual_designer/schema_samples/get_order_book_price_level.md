# オーダーブックの価格レベルを取得する

このスキーマは買い板の第 5 レベルの価格を読み取ります。

![Designer イベントモデル 00](../../../../../images/designer_event_model_00.png)

[板情報](../elements/market_depths/order_book.md) の出力を、**板情報** 型の [コンバーター](../elements/converters/converter.md) に接続します。

**プロパティ** を開いて `Bids[4].Price` と入力し、**適用** をクリックします。インデックスは 0 から始まるため、4 は買い板の第 5 レベルです。数量を取得するには `Bids[4].Volume` を使います。そのレベルが存在しないときは値が出力されません。

## 推奨コンテンツ

[ギャラリー](../../../strategy_gallery.md)
