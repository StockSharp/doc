# Libro de órdenes truncado

![Captura de Libro de órdenes truncado](../../../../../../images/designer-marketdepthtruncatediagramelement-00.png)

El cubo se usa para obtener un libro de órdenes truncado a una profundidad especificada.

### Conectores de entrada

- **Libro de órdenes** es un libro de órdenes que debe truncarse.

### Conectores de salida

- **Libro de órdenes** es el libro de órdenes truncado.

### Parámetros

- **Profundidad** – profundidad máxima del libro de órdenes.

## Revise el límite de profundidad del libro de órdenes

Deje tres niveles en cada lado y pase el resultado al [Conversor](../converters/converter.md). Para una orden de compra, especifique `Bids[2].Price`. En el ejemplo del primer screenshot, el precio es 305,21. Seleccionar `Bids[4].Price` no generará una señal porque el quinto nivel ha sido excluido. De manera similar, verifique `Asks[2].Price` en el lado de venta.

![Limitar el número de niveles del libro](../../../../../../images/designer-depth-limit.png)

## Contenido recomendado

[Libro IV](../options/iv_book.md)
