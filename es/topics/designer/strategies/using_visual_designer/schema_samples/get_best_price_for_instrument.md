# Obtener el mejor precio para un instrumento

Este esquema lee el mejor precio comprador del instrumento seleccionado.

![Designer Obtener las mejores cotizaciones para la herramienta 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

El cubo [Libro de órdenes](../elements/market_depths/order_book.md) recibe actualizaciones del instrumento elegido en la estrategia si su entrada de instrumento queda sin conectar. Conecte su salida a un [Convertidor](../elements/converters/converter.md).

Seleccione el tipo **Libro de órdenes**. Abra **Propiedad**, escriba `BestBid.Price` y haga clic en **Aplicar**. Cada actualización que contenga ofertas de compra emite el mejor precio comprador.

## Par incompleto y tiempo de espera

Reproduzca una grabación en la que llegue primero el precio vendedor sin precio comprador. Fije el [tiempo de espera de sincronización](../elements/common/sync.md) en un segundo. En el ejemplo, la siguiente actualización llega 23 segundos después. No debe completar el par caducado. Las cotizaciones válidas siguientes son 305,26 y 305,22, con un diferencial de 0,04.

## Contenido recomendado

[Obtener posición actual](get_current_position.md)
