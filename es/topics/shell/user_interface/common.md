# Común

La pestaña **Común** muestra lo que ha llegado desde la conexión: carteras, posiciones, órdenes, operaciones propias e instrumentos.

![Shell común 00](../../../images/shell-common-00.png)

El área está formada por paneles independientes. Cualquiera de ellos se puede arrastrar por el título a otro sitio, dividir el área en vertical o en horizontal, desacoplar el panel en una ventana aparte y volver a acoplarlo. La disposición se guarda con el botón **Guardar diseño** de la barra de comandos y se restaura en el siguiente inicio.

| Panel | Qué muestra |
|---|---|
| **Posiciones** | portafolios y posiciones por ellas |
| **Órdenes** | las órdenes y los rechazos de registro |
| **Mis operaciones** | las operaciones propias |
| **Instrumentos** | instrumentos seleccionados y sus cotizaciones |

Mientras no se haya establecido la conexión, los paneles están vacíos, y en la barra de estado de la parte inferior de la ventana se muestra una sugerencia de que hay que conectarse.

A la derecha de la barra de comandos se muestra cuántos instrumentos, carteras, órdenes y operaciones hay ahora en el área.

## Monitorear dos contratos de futuros

Después de [conectar a Binance Futures Demo](../connections_settings.md) el directorio de instrumentos ya contiene contratos disponibles. La lista de observaciones puede estar vacía en este momento.

1. Abra **Instrumentos** y haga clic en **+**. En el campo superior de la tabla etiquetada **En almacenamiento**, escriba `BTCUSDT`.
2. Seleccione la fila con el código exacto `BTCUSDT` y mercado `BNBFT`. En la lista, puede haber contratos con una fecha en el nombre. Use la flecha derecha para mover los futuros seleccionados a la lista **Activado**.
3. Reemplace la consulta de búsqueda por `ETHUSDT`, agregue un segundo contrato y haga clic en **OK**. Ambas filas deben permanecer en la tabla.

![Dos contratos de futuros en la lista de selección](../../../images/shell-watch-pair-00.png)

Después de recibir ofertas, compara los precios de las últimas operaciones. Haga clic en cada fila para ver a la derecha el tamaño del tick, el paso de volumen y el volumen mínimo. Las ofertas pueden aparecer en momentos diferentes.

![Cotizaciones de dos contratos y parámetros de ETHUSDT](../../../images/shell-watch-prices-00.png)

Para eliminar un contrato, selecciónelo en la lista de la derecha y haga clic en la flecha de izquierda. **Cancelar** mantiene el conjunto original, **OK** guarda el cambio.

## Cómo verificar operaciones

Busque la orden en **Órdenes** y verifique su número, estado y cantidad restante. Para este número de orden en **Mis operaciones**, puede localizar una o varias ejecuciones. En **Posiciones**, verifique la cantidad final para el portafolio y instrumento requeridos. Un cambio de precio en la tabla **Instrumentos** no implica necesariamente que se haya producido una operación en la cuenta.

### Dos operaciones en un milisegundo

En la demostración, la posición antes de la venta era 0,003. Una orden de 0,006 generó dos ejecuciones a las 06:52:39,565 UTC. La primera ejecutó 0,0012 a 47 200 y la segunda ejecutó 0,0048 a 47 198,30. Las dos filas tienen IDs de operación diferentes y el mismo ID de orden.

Sume las cantidades de ejecución y verifique la posición tras cada ejecución. La primera deja una posición de 0,0018 y la segunda la reduce a −0,003. Mantener solo una fila por timestamp da volúmenes y totales de posición incorrectos. Al verificar el balance, incluya la comisión en cada ejecución.

## Contenido recomendado

[Tiempo real](real_time.md)

[Registros](log.md)
