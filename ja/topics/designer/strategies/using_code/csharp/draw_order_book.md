# 板情報の描画

コードから作成したストラテジーは、[板情報](../../../user_interface/components/order_book.md) パネルに、[板情報パネル](../../using_visual_designer/elements/market_depths/order_book_panel.md) キューブと同様にデータを描画できます。そのためには、次のコードを記述する必要があります。

1. [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource) インターフェイスの派生を作成します。**Designer** はこれを使用してソースを識別します。この例では、インターフェイスの既定実装である [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource) クラスを使用しています。

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources) プロパティをオーバーライドします。

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

これにより、ストラテジーは外部コード (この場合は [板情報](../../../user_interface/components/order_book.md) パネル) に、利用可能な板情報のソースを示します。複数のソースが発生するのは、ストラテジーが複数の板情報 (異なる銘柄、または各種変更を加えた板情報、たとえば [間引き板情報](../../using_visual_designer/elements/market_depths/sparse_order_book.md) など) を扱う場合です。

3. `OnStarted2(DateTime time)` で板情報の購読を初期化します。この例では価格レベルがあるスナップショットを描画します。バックテストの終了後も最後に気配があった板情報が表示されます。

```cs
var bookSubscription = new Subscription(DataType.MarketDepth, Security);

bookSubscription
	.WhenOrderBookReceived(this)
	.Do(book =>
	{
		if (!book.IsFullEmpty())
			DrawOrderBook(bookSubscription, _bookSource, book);
	})
	.Apply(this);

Subscribe(bookSubscription);
```

Do ハンドラー内では、板情報を描画用に送信する [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)) メソッドが呼び出されます。

4. [板情報](../../../user_interface/components/order_book.md) パネルを開き、ソース一覧から `Book from C#` を選びます。

  ![Designer ソースコード板情報 00](../../../../../images/designer-source-code-order-book-00.png)

5. テスト用にストラテジーを起動すると、板情報にデータが入力されます。

  ![Designer ソースコード板情報 01](../../../../../images/designer-source-code-order-book-01.png)

## 購読の確認とチャートの確認

選択された銘柄の板情報を購読します。ハンドラ内で、同じ購読、パネルソース、および取得したスナップショットを `DrawOrderBook` に渡します。グラフィカルコンポーネントで対応するソース名を選択します。ハンドラにブレークポイントを設定し、再実行後に最初のレベルをテーブルと比較します。

2025年4月1日のチュートリアル記録には、828枚のスクリーンショットがありました。短縮起動とフル起動を確認の上、テストを繰り返してください。再起動後、1つのサブスクリプションが複数のハンドラーに変換されないことを確認してください。

![戦略コード内の板更新ハンドラー](../../../../../images/designer-depth-handler.png)
