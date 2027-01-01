# Seleccionar fuente

Para añadir una nueva fuente de datos de mercado, abra el menú **Archivo** y seleccione la opción **Fuentes**, o pulse el botón **Fuentes** de la barra de herramientas.

![Archivo → Fuentes](../../../images/hydra-source-choose.png)

Se abrirá la lista de fuentes. Se pueden marcar varias a la vez (con un clic en la casilla o en el nombre) y pulsar **Agregar seleccionados**.

![Fuentes • ByBit](../../../images/hydra-source-add.png)

Puede añadir varias veces la misma fuente. Cada instancia tiene sus propios instrumentos, fechas y ajustes de conexión. Para distinguir las tareas, asigne un nombre a cada una en **General → Encabezado**.

![ByBit A / ByBit B](../../../images/hydra-two-sourse.png)

Para que la fuente descargue datos después de hacer clic en el botón **Inicio**, debe estar habilitada. Para ello sirve el interruptor ![Hydra fuente activar desactivar](../../../images/hydra-source-on-off.png): lo tiene cada fuente en el panel **Tareas** y también está encima de la tabla de instrumentos de la fuente (**Habilitado**). La fuente se puede habilitar antes o después de añadir instrumentos.

Una fuente innecesaria se elimina con el comando **Eliminar** del menú contextual de la fuente en el panel **Tareas**.

Marque **Conexión** en el panel derecho para ver los ajustes del conector. En ByBit aparecen la clave, el secreto, el modo de demostración, los segmentos de mercado y la dirección. Las opciones dependen de la fuente.

![ByBit • Conexión](../../../images/hydra-setting-source-button.png)

La configuración común para todas las fuentes se encuentra en la sección [Configuración común de conexión](common_connection_settings.md).

Cada conexión tiene sus propias características. El enlace [Lista de conectores](../data_sources.md) contiene una lista de conectores y sus ajustes.

**Ver [tutorial en video](../videos/sources_samples.md)**

## Dos instancias de la misma fuente

En la imagen, **ByBit A** está habilitada y **ByBit B** está deshabilitada. Al pulsar **Inicio** solo se iniciará la primera tarea. Cambiar de pestaña permite consultar otra tarea sin modificar su estado.
