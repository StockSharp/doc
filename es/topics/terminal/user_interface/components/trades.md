# Operaciones

El componente de operaciones de Terminal muestra las operaciones ejecutadas por la estrategia y sus detalles. La guía compartida describe la tabla de operaciones.

Consulte

[Operaciones](../../../designer/user_interface/components/trades.md)

## Cómo asociar ejecuciones con una orden

En la tabla de órdenes, busque el número de la operación deseada y la cantidad restante. Para sus propias transacciones, seleccione el mismo portafolio e instrumento. Busque todas las ejecuciones para una orden y compárelos por sus números. Dos operaciones diferentes pueden tener el mismo tiempo hasta en milisegundos.

En el ejemplo de reversión, una orden de venta de 0,006 se ejecuta en dos partes: 0,0012 y 0,0048. Se necesitan ambas líneas para calcular la posición. Cuando participan múltiples precios, el precio promedio de ejecución se obtiene dividiendo la suma de los productos de precios y volúmenes entre el volumen total. Verifique el resultado contra [la posición](positions.md).
