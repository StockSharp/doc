# Desenhar o livro de ordens

Uma estratégia criada a partir de código pode desenhar dados no painel [Livro de ordens](../../../user_interface/components/order_book.md), de forma semelhante ao cubo [Painel de livro de ordens](../../using_visual_designer/elements/market_depths/order_book_panel.md). Para isso, é necessário escrever o seguinte código.

1. Crie um descendente da interface [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource), que o **Designer** usa para identificar a fonte. No exemplo, é usada a classe [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource), que é a implementação predefinida da interface:

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. Substitua a propriedade [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources):

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

Assim, a estratégia indicará ao código externo (neste caso, o painel [Livro de ordens](../../../user_interface/components/order_book.md)) quais as fontes de livros de ordens disponíveis. A multiplicidade de fontes ocorre quando a estratégia trabalha com vários livros de ordens (instrumentos diferentes, ou livros de ordens com várias modificações, como, por exemplo, um [livro de ordens afinado](../../using_visual_designer/elements/market_depths/sparse_order_book.md)).

3. Inicialize a subscrição do livro de ordens em `OnStarted2(DateTime time)`. O exemplo apresenta os instantâneos que contêm níveis de preço. Assim, o último livro com cotações continua visível no fim do teste histórico.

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

No manipulador Do, é feita uma chamada ao método [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)), que envia o livro de ordens para desenho.

4. Abra o painel [Livro de ordens](../../../user_interface/components/order_book.md) e selecione `Book from C#` na lista de fontes.

  ![Designer livro de ordens com código-fonte 00](../../../../../images/designer-source-code-order-book-00.png)

5. Depois de lançar a estratégia para teste, o livro de ordens será preenchido com dados:

  ![Designer livro de ordens com código-fonte 01](../../../../../images/designer-source-code-order-book-01.png)
