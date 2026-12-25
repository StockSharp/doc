# Órdenes

El componente **Órdenes** es una tabla con órdenes que muestra información completa sobre todas las órdenes de la estrategia.

La lista situada sobre la tabla elige qué órdenes mostrar: **Todo**, solo las activas (**Activo**), las ejecutadas (**Hecho**) o las rechazadas (**Fallido**).

![Captura de Órdenes](../../../../images/designer-applications-00.png)

Cómo copiar las filas de la tabla, buscarlas y filtrarlas, y configurar las columnas se describe en la sección [Trabajo con tablas](../../../terminal/user_interface/tables.md).

## Ejecución parcial

Una orden de venta por 0,615 tiene 0,017 restante después de la primera ejecución de 0,598. Compare la cantidad restante con la cantidad original menos la suma de [las ejecuciones de esta orden](trades.md). Si cancela el resto, el estado puede ser **Cancelado** mientras la [posición](positions.md) siga abierta.

## Contenido recomendado

[Operaciones](trades.md)
