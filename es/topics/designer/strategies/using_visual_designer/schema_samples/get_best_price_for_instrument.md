# Obtener el mejor precio para un instrumento

Este esquema lee el mejor precio comprador del instrumento seleccionado.

![Designer Obtener las mejores cotizaciones para la herramienta 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

El cubo [Libro de órdenes](../elements/market_depths/order_book.md) recibe actualizaciones del instrumento elegido en la estrategia si su entrada de instrumento queda sin conectar. Conecte su salida a un [Convertidor](../elements/converters/converter.md).

Seleccione el tipo **Libro de órdenes**. Abra **Propiedad**, escriba `BestBid.Price` y haga clic en **Aplicar**. Cada actualización que contenga ofertas de compra emite el mejor precio comprador.

## Contenido recomendado

[Obtener posición actual](get_current_position.md)
