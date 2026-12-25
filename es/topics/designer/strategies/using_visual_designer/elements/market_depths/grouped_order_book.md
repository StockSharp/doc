# Libro de órdenes agrupado

![Designer Libro de órdenes agrupado 01](../../../../../../images/designer-grouped-order-book-01.png)

![Designer Libro de órdenes agrupado 00](../../../../../../images/designer-grouped-order-book-00.png)

El cubo agrupa los niveles de precio de cada lado del libro de órdenes y suma sus volúmenes. En el ejemplo, el rango de precios es 3. Las compras con volumen 1 a 100 y volumen 2 a 99 se muestran juntas con volumen 3 a 100.

### Conectores de entrada

- **Libro de órdenes** - libro de órdenes que se debe agrupar.

### Conectores de salida

- **Libro de órdenes** - libro de órdenes agrupado.

### Parámetros

- **Rango de precios** - rango de precios en el que se agruparán las órdenes.

## Verifique la suma de los volúmenes

Establezca el rango en 0,02 y compárese la primera instantánea con el libro de órdenes original. Sume los volúmenes de los niveles originales que entran en el primer grupo y verifique el precio en la frontera del siguiente grupo. Repita en el otro lado y cambie el rango a 0,03.

Con una instantánea completa no modificado, la suma en cada lado se mantiene. Al final del registro de control para `SBER@MICEX`, este valor asciende a 13 031 en el lado de compra y 17 386 en el lado de venta. No comparen las sumas tras una restricción adicional de profundidad.

![Agrupación de órdenes por precio en el libro](../../../../../../images/designer-grouped-depth.png)

## Contenido recomendado

[Libro de órdenes disperso](sparse_order_book.md)
