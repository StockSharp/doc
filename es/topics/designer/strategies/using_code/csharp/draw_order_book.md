# Dibujo del libro de órdenes

Una estrategia creada desde código puede dibujar datos en el panel [Libro de órdenes](../../../user_interface/components/order_book.md) de forma similar al cubo [Panel de libro de órdenes](../../using_visual_designer/elements/market_depths/order_book_panel.md). Para ello, debe escribirse el siguiente código.

1. Cree un descendiente de la interfaz [IOrderBookSource](xref:StockSharp.Algo.Strategies.IOrderBookSource), que **Designer** usa para identificar la fuente. En el ejemplo se usa la clase [OrderBookSource](xref:StockSharp.Algo.Strategies.OrderBookSource), que es la implementación predeterminada de la interfaz:

```cs
private static readonly OrderBookSource _bookSource = new OrderBookSource("Book from C#");
```

2. Sobrescriba la propiedad [OrderBookSources](xref:StockSharp.Algo.Strategies.Strategy.OrderBookSources):

```cs
public override IEnumerable<IOrderBookSource> OrderBookSources
	=> new[] { _bookSource };
```

Así, la estrategia indicará al código externo (en este caso, al panel [Libro de órdenes](../../../user_interface/components/order_book.md)) qué fuentes de libros de órdenes están disponibles. La multiplicidad de fuentes aparece cuando la estrategia trabaja con varios libros de órdenes (distintos instrumentos, o libros de órdenes con diversas modificaciones, como por ejemplo un [libro de órdenes reducido](../../using_visual_designer/elements/market_depths/sparse_order_book.md)).

3. Inicialice la suscripción al libro de órdenes en `OnStarted2(DateTime time)`. El ejemplo dibuja las instantáneas con niveles de precio. Así, el último libro con cotizaciones sigue visible al finalizar la prueba.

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

En el manejador Do se llama al método [DrawOrderBook](xref:StockSharp.Algo.Strategies.Strategy.DrawOrderBook(StockSharp.BusinessEntities.Subscription,StockSharp.Algo.Strategies.IOrderBookSource,StockSharp.Messages.IOrderBookMessage)), que envía el libro de órdenes para dibujarlo.

4. Abra el panel [Libro de órdenes](../../../user_interface/components/order_book.md) y seleccione `Book from C#` en la lista de fuentes.

  ![Designer libro de órdenes con código fuente 00](../../../../../images/designer-source-code-order-book-00.png)

5. Después de iniciar la estrategia para pruebas, el libro de órdenes se llenará con datos:

  ![Designer libro de órdenes con código fuente 01](../../../../../images/designer-source-code-order-book-01.png)

## Verifique la suscripción y el gráfico

Suscribirse al libro de órdenes del instrumento seleccionado. En el manejador, pase la misma suscripción, la fuente del panel y la instantánea obtenida a `DrawOrderBook`. En el componente gráfico, seleccione el nombre de la fuente correspondiente. Establezca un punto de interrupción en el manejador y compara los primeros niveles con la tabla tras reanudar.

En la historia del tutorial del 1 de abril de 2025, habían 828 capturas de pantalla. Revise el inicio rápido y completo, luego repita la prueba. Una suscripción no debe convertirse en múltiples manejadores tras un reinicio.

![Gestor de cambios del libro de órdenes en el código de la estrategia](../../../../../images/designer-depth-handler.png)
