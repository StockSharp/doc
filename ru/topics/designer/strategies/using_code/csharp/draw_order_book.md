# Отрисовка стакана

Стратегия из кода может отрисовывать на панели [Стакана](../../../user_interface/components/order_book.md) данные аналогично кубику [Стакан](../../using_visual_designer/elements/market_depths/order_book_panel.md). Для этого необходимо написать следующий код.

1. Создать наследника интерфейса [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource), который **Дизайнер** использует для идентификации источника. В случае примера используется класс [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource), который является реализацией интерфейса по умолчанию:

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. Переопределить свойство [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources):

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

Таким образом стратегия будет указывать внешнему коду (в данном случае, панели [Стакана](../../../user_interface/components/order_book.md)), какие источники стаканов доступны. Множество источников бывает в том случае, когда стратегия работает с несколькими стаканами (разные инструменты или стаканы с различными модификациями, как например [Разреженный стакан](../../using_visual_designer/elements/market_depths/sparse_order_book.md)).

3. Инициализируйте подписку на стакан в `OnStarted2(DateTime time)`. Пример рисует снимки, в которых есть ценовые уровни. После бэктеста виден последний стакан с котировками.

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

В обработчике Do делается вызов метода [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)), который отправляет стакан на отрисовку.

4. Откройте панель [Стакан](../../../user_interface/components/order_book.md) и выберите `Book from C#` в списке источников.

  ![Designer стакан с исходным кодом 00](../../../../../images/designer-source-code-order-book-00.png)

5. После запуска стратегии на тестирование стакан будет заполняться данными:

  ![Designer стакан с исходным кодом 01](../../../../../images/designer-source-code-order-book-01.png)

## Как проверить подписку и отрисовку

Подпишитесь на стакан выбранного инструмента. В обработчике передайте в `DrawOrderBook` ту же подписку, источник панели и полученный снимок. В графическом компоненте выберите соответствующее имя источника. Установите точку останова в обработчике и сравните первые уровни с таблицей после продолжения.

В учебной истории за 1 апреля 2025 года 828 снимков. Проверьте короткий и полный запуск, затем повторите тест. Одна подписка не должна превращаться в несколько обработчиков после повторного старта.

![Обработчик обновлений стакана в коде стратегии](../../../../../images/designer-depth-handler.png)
