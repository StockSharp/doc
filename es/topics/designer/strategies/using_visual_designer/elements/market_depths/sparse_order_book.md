# Libro de órdenes disperso

![Designer Libro de órdenes disperso 01](../../../../../../images/designer-sparse-order-book-01.png)

![Designer Libro de órdenes disperso 00](../../../../../../images/designer-sparse-order-book-00.png)

El cubo rellena los huecos en ambos lados del libro de órdenes y entre los mejores precios de compra y venta. Los niveles insertados tienen volumen cero. Con un paso de 1, la captura muestra niveles añadidos a 98 y 101.

### Conectores de entrada

- Libro de órdenes – el libro de órdenes original.

### Conectores de salida

- Libro de órdenes – el libro de órdenes con los niveles que faltaban.

### Parámetros

- **Rango de precios** – paso entre los niveles insertados, expresado en unidades de precio.

## Distinga un nivel de precio vacío de una orden

Compare la misma instantánea a intervalos de 0,01 y 0,02. Las filas añadidas tienen volumen cero. Para leer los precios mejores reales en esta tabla, busque el primer volumen no nulo en cada lado. Para el cálculo de la spread basado en órdenes originales, use el libro de órdenes antes de insertar niveles vacíos.

![Intervalo para insertar niveles de precio ausentes](../../../../../../images/designer-sparse-depth.png)

## Contenido recomendado

[Libro IV](../options/iv_book.md)

[Libro de órdenes truncado](truncated_order_book.md)
