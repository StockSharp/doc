# Libro de órdenes

El componente **Libro de órdenes** es una tabla de órdenes limitadas de compra y venta. En la parte superior del componente debe seleccionar la fuente de datos desde la que se recibirán los datos. La fuente de datos es el cubo [Panel de libro de órdenes](../../strategies/using_visual_designer/elements/market_depths/order_book_panel.md).

En la estrategia puede usar simultáneamente varios tipos distintos de libros de órdenes (o de distintos instrumentos) y mostrarlos en distintos paneles.

![Designer Panel de profundidad de mercado](../../../../images/designer-panel-market-depth.png)

La captura muestra la fuente `Raw book` en una prueba con datos históricos de BTCUSDT. El selector también ofrece el libro agrupado y el libro con los niveles de precio que faltaban para la misma estrategia.

## Cómo coincidir el libro de órdenes con una operación

Compruebe el código y el centro de negociación. Para una compra, identifique la mejor oferta de venta anterior y la primera imagen del libro posterior a la operación. Compare las horas con precisión de milisegundos. La imagen muestra las órdenes restantes en cada nivel. Consulte el volumen negociado en la [cinta de operaciones](tick_trades.md) y la ejecución propia en las [operaciones de la estrategia](trades.md).

## Contenido recomendado

[Posiciones](positions.md)
