# Registros

La pestaña **Registros** muestra todo lo que la aplicación comunica sobre su funcionamiento: mensajes de la conexión, de las estrategias, de la emulación y del propio Shell.

![Shell registro](../../../images/shell-log-00.png)

Cada entrada consta de la hora, el nivel (depuración, información, advertencia, error), el origen y el texto. Las entradas de las estrategias están marcadas con el identificador de la estrategia, por lo que, con varias estrategias funcionando a la vez, se ve de quién es cada mensaje.

Encima de la tabla se muestra cuántos errores y advertencias se han acumulado, y un botón que vacía el registro. La propia tabla permite filtrar las entradas por nivel, buscar por texto, elegir las columnas y exportar el contenido.

Los registros son el primer sitio donde mirar si una estrategia no se inicia, no registra órdenes o la ejecución sobre historial termina justo después de empezar.

## ¿Cómo encontrar la causa de una reversión omitida?

Abra el registro tras [la prueba con límite de volumen](emulation.md). En la tabla de órdenes, el estado se muestra como **Error**, aunque el contador de errores en el registro es cero. El disparador de la regla de riesgo se registra como una advertencia.

1. Amplíe **Común → Estrategias** y seleccione el robot deseado. Busque la primera advertencia. En los mensajes adjuntos, puede ver cuándo se bloquea la negociación y cuándo se levanta la restricción.

![Mensajes de la estrategia al activarse la regla de riesgo](../../../images/shell-risk-log-00.png)

2. En el campo de búsqueda, introduzca `StopTrading`. Si las líneas desaparecen, verifique si **Advertencias** están habilitadas. La búsqueda tiene en cuenta los niveles y fuente seleccionados.

![Búsqueda de avisos por nombre de acción](../../../images/shell-log-search-00.png)

3. Volver al origen **Común**, habilitar **Mensajes**, y reemplazar la consulta por `Started`. Encontrar la fuente y el momento de la transición al estado operativo. El mismo texto aparece al salir de este estado. Leer ambas partes de la línea con la flecha.

![Búsqueda de cambios de estado del simulador en el registro](../../../images/shell-log-start-00.png)

Borra la barra de búsqueda antes de la próxima iniciación. Si desea ver los nuevos mensajes cuando lleguen, active **Desplazamiento automático**.

Para averiguar la causa del rechazo, abra **Mis operaciones**. En la prueba de referencia se vendió una unidad el 2 de marzo a las 06:45 UTC. La compra siguiente de dos unidades debía invertir la posición el 3 de marzo a las 06:30 UTC. Cuando se activa la regla de volumen, esa compra no se ejecuta. Busque la advertencia de la estrategia en ese instante. En una copia independiente en emulación, quite la regla que está probando y repita la prueba sin cambiar nada más. Compruebe que vuelva a aparecer la compra.

## Contenido recomendado

[Común](common.md)
