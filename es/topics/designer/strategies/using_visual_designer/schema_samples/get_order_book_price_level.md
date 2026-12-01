# Obtener nivel de precio del libro de órdenes

Este esquema lee el precio del quinto nivel de compra.

![Designer modelo de eventos 00](../../../../../images/designer_event_model_00.png)

Conecte la salida de [Libro de órdenes](../elements/market_depths/order_book.md) a un [Convertidor](../elements/converters/converter.md) de tipo **Libro de órdenes**.

Abra **Propiedad**, escriba `Bids[4].Price` y haga clic en **Aplicar**. Los índices empiezan por 0, de modo que el índice 4 selecciona el quinto nivel de compra. Para obtener su volumen, use `Bids[4].Volume`. Si falta ese nivel, el convertidor no emite ningún valor.

## Contenido recomendado

[Galería](../../../strategy_gallery.md)
