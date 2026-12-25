# Operaciones

El componente **Operaciones** es una tabla con operaciones que muestra información completa sobre todas las operaciones de la estrategia:

![Designer Transacción 00](../../../../images/designer-trades-00.png)

Para verificar una operación individual, busque el número de orden en la tabla [órdenes](orders.md), luego localice su ejecución en las transacciones. Compara la hora, la dirección, el precio y el volumen. Si existen múltiples ejecuciones, considere cada una. Verifique el resultado contra el cambio en la [posición](positions.md). El precio de la orden y el precio de ejecución de la transacción pueden diferir.

## Múltiples ejecuciones para una orden

Seleccione las filas con el mismo número de orden y sume las cantidades. En este ejemplo, tres ejecuciones corresponden a 0,612 de una orden de venta inmediata por 0,615. Solo el resto de 0,003 es cancelado. Para calcular el precio promedio de ejecución a través de varios precios, multiplique cada precio por su cantidad ejecutada, sume los productos y divida por la cantidad total ejecutada.

![Una orden de venta ejecutada a distintos precios](../../../../images/designer-partial-fills.png)

## Contenido recomendado

[Curva de P&L](pnl_equity.md)
