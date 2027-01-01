# Interfaz del programa

La ventana de [Hydra](../hydra.md) consta del menú, la barra de comandos situada debajo, los paneles **Tareas** y **Analítica** a la izquierda, el panel **Registros** abajo y los documentos en el centro: paneles de fuentes, de herramientas y de datos de mercado. En la parte inferior de la ventana está la barra de estado.

![Hydra • Binance, ByBit A, ByBit B](../../images/hydra-user-interface-00.png)

## Menú

- **Archivo** — adición de [fuentes](data_sources.md) y herramientas, [configuración general](misc/settings.md), [configuración del proxy](misc/network_settings.md), [restablecimiento de la configuración](misc/settings_reset.md) y salida.
- **Datos del mercado** — paneles para ver los datos de mercado del almacenamiento: instrumentos, mercados, operaciones, libros de órdenes, velas, registro de órdenes, Level 1, noticias, transacciones, posiciones, así como el [gráfico](working_with_data/chart.md), la analítica y la mesa de opciones.
- **Importar** — [importación](importing.md) de datos desde archivos, [sincronización](misc/synchronization.md) del almacenamiento y construcción de su índice.
- **Servidor** — [modo servidor](server_mode/settings.md): activación, configuración de red, usuarios y suscripciones de los clientes.
- **Remotamente** — control remoto de Hydra mediante el bot de Telegram ([Panel de control](../telegram_services/control_panel.md)) y la ventana **Canales** con la lista de canales de Telegram a los que Hydra envía mensajes.

Pulse el globo de la barra de título para cambiar de idioma. A su lado están los botones para cambiar el tema y contactar con soporte. Consulte la versión de Hydra en **Archivo → Acerca del programa**.

En macOS, el menú pasa a la barra de menús del sistema.

## Barra de comandos

La barra de herramientas bajo el menú permite iniciar y detener tareas, añadir fuentes, abrir la lista de instrumentos y ver datos en una tabla o en un [gráfico](working_with_data/chart.md).

## Tareas

En el panel **Tareas** de la izquierda, las tareas están organizadas en los grupos **Fuentes** y **Herramientas**. Cada grupo muestra el número de tareas y un botón **+** que añade una nueva. Cada tarea tiene un punto (verde si la tarea está habilitada), un icono, el nombre, una línea con su estado actual y un interruptor; el icono del reloj indica que la tarea tiene definido un horario de trabajo. Un doble clic abre el panel de la tarea, y un clic derecho, un menú con las opciones **Abrir** y **Eliminar**.

![Tareas • Fuentes](../../images/hydra-user-interface-01.png)

Mientras no hay nada abierto en el centro de la ventana, allí se muestra la pantalla de bienvenida con los botones **Añadir fuentes** y **Añadir herramientas**.

Mientras dura un trabajo largo, por ejemplo, la lectura de un almacenamiento grande o la adición de una fuente, la ventana queda cubierta por una capa semitransparente con la descripción de lo que se está haciendo.

## Panel de la tarea

Despliegue la fila de un instrumento para ver el período, el estado y el número de registros de cada tipo de datos. Seleccione una fila y ajuste las fechas debajo de la tabla. Puede definir períodos distintos para **Ticks** y para las velas **m5**. El panel derecho contiene los ajustes de conexión y de la tarea.

![Binance • Tipos de datos](../../images/hydra-user-interface-02.png)

## Barra de estado

La barra de estado muestra el número de instrumentos, el estado de la conexión y los contadores de datos recibidos. A la derecha aparecen la operación actual y el uso de memoria.

## Véase también

[Primer inicio](first_start.md)

[Fuentes de datos](data_sources.md)
