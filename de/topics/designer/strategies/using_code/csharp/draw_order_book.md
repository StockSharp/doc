# Orderbuch zeichnen

Eine Strategie aus Code kann Daten im Panel [Orderbuch](../../../user_interface/components/order_book.md) ähnlich wie der Würfel [Orderbuch-Panel](../../using_visual_designer/elements/market_depths/order_book_panel.md) zeichnen. Dafür muss der folgende Code geschrieben werden.

1. Erstellen Sie einen Nachfolger der Schnittstelle [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource), die **Designer** verwendet, um die Quelle zu identifizieren. Im Beispiel wird die Klasse [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource) verwendet, die die Standardimplementierung der Schnittstelle ist:

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. Überschreiben Sie die Eigenschaft [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources):

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

Damit teilt die Strategie externem Code, in diesem Fall dem Panel [Orderbuch](../../../user_interface/components/order_book.md), mit, welche Orderbuchquellen verfügbar sind. Mehrere Quellen entstehen, wenn die Strategie mit mehreren Orderbüchern arbeitet, zum Beispiel mit unterschiedlichen Instrumenten oder Orderbüchern mit verschiedenen Modifikationen wie einem [ausgedünnten Orderbuch](../../using_visual_designer/elements/market_depths/sparse_order_book.md).

3. Initialisieren Sie das Orderbuch-Abonnement in `OnStarted2(DateTime time)`. Das Beispiel zeichnet nur Momentaufnahmen mit Preisstufen. So bleibt das letzte Orderbuch mit Kursen nach dem Test mit historischen Daten sichtbar.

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

Im Do-Handler wird die Methode [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)) aufgerufen, die das Orderbuch zum Zeichnen sendet.

4. Öffnen Sie das Panel [Orderbuch](../../../user_interface/components/order_book.md) und wählen Sie `Book from C#` in der Quellenliste.

  ![Designer Quellcode-Orderbuch 00](../../../../../images/designer-source-code-order-book-00.png)

5. Nach dem Start der Strategie zum Testen wird das Orderbuch mit Daten gefüllt:

  ![Designer Quellcode-Orderbuch 01](../../../../../images/designer-source-code-order-book-01.png)

## Prüfen Sie die Abonnement und das Diagramm

Abonnieren Sie das Orderbuch des ausgewählten Instruments. Im Handler übergeben Sie die gleiche Abonnement, die Panelquelle und den erhaltenen Schnittstellenstand an `DrawOrderBook`. In der grafischen Komponente wählen Sie den entsprechenden Quellennamen aus. Legen Sie einen Breakpoint im Handler fest und vergleichen Sie die ersten Levels mit der Tabelle nach Wiederbelebung.

Im Tutorial-Historie vom 1. April 2025 wurden 828 Screenshots erstellt. Prüfen Sie den kurzen und langen Start, dann wiederholen Sie den Test. Eine Abonnement sollte nach einem Neustart nicht in mehrere Handler umgewandelt werden.

![Verarbeitung von Orderbuchänderungen im Strategiecode](../../../../../images/designer-depth-handler.png)
