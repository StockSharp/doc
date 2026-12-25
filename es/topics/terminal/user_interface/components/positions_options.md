# Posiciones (opciones)

**Posiciones (opciones)** es una representación gráfica de la posición por opciones: cómo depende su indicador del precio del activo subyacente.

Las opciones se eligen con el mismo filtro que en la [mesa de opciones](option_desk.md): activo subyacente, fecha de expiración, rango de strikes y las propias opciones. El cálculo «qué pasaría si» debajo del filtro muestra la posición con otro precio del activo subyacente y en otra fecha.

En la lista **Valor** se elige qué representar: **P/L**, **Delta**, **Gamma**, **Theta**, **Vega** o **Rho**. Debajo del gráfico hay una tabla de valores según los precios del activo subyacente: **Precio**, P/L actual, P/L a la **Expiración** y las griegas.

![Terminal opciones del gráfico de posiciones 00](../../../../images/terminal-graph-options-positions-00.png)

## Chequeo de escenario con dos opciones

El ejemplo modela una orden de compra de opción y una orden de venta de opción con la misma fecha de vencimiento y un precio de ejercicio de 47 000. El gráfico muestra el valor actual y la remuneración al vencimiento. Cambiar la escena no envía órdenes.

![Valor actual y pago al vencimiento de una posición con dos opciones](../../../../images/terminal-option-two-legs.png)

En la fila de 47 000 el rendimiento al vencimiento es cero, mientras que el valor antes del vencimiento puede ser positivo. A un precio subyacente de 47 094 la opción de compra paga 94 por unidad. A 46 906 la opción de venta paga la misma cantidad. Estos montos excluyen primas y comisiones.

Mueva la fecha de liquidación manteniendo el plazo del contrato sin cambios. Luego, abra la selección de opciones, elimine la put de la lista derecha y confirme el cambio. Al vencimiento, solo quedarán las partes de la gráfica de beneficio del lado derecho. Para volver al escenario original, agregue la put nuevamente y reinicie la fecha.

## Contenido recomendado

[Mesa de opciones](option_desk.md)
