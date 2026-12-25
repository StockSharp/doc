# Obtener nivel de precio del libro de órdenes

Este esquema lee el precio del quinto nivel de compra.

![Designer modelo de eventos 00](../../../../../images/designer-event-model-00.png)

Conecte la salida de [Libro de órdenes](../elements/market_depths/order_book.md) a un [Convertidor](../elements/converters/converter.md) de tipo **Libro de órdenes**.

Abra **Propiedad**, escriba `Bids[4].Price` y haga clic en **Aplicar**. Los índices empiezan por 0, de modo que el índice 4 selecciona el quinto nivel de compra. Para obtener su volumen, use `Bids[4].Volume`. Si falta ese nivel, el convertidor no emite ningún valor.

## Revise el resultado cuando el libro de órdenes tiene demasiados niveles

Inserte el [libro de órdenes truncado](../elements/market_depths/truncated_order_book.md) con profundidad 3 antes del conversor. Compare las pausas en la entrada y la salida del conversor. Siguen llegando instantáneas del libro aunque falte el quinto nivel. No sustituya el precio ausente por cero.

## Contenido recomendado

[Galería](../../../strategy_gallery.md)
