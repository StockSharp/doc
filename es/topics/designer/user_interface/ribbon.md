# Cinta

## ¿Cómo encontrar el comando necesario?

Seleccione **Común → Datos del mercado**. Especifique el código, luego verifique el centro de negociación en la fila encontrada. Este comando abre una lista de referencia. Para realizar cálculos, abra el documento de estrategia desde **Esquemas** y navegue hasta **Prueba histórica**. Si **Inicio** no está disponible, verifique el documento activo actual y el estado del cálculo anterior. Los comandos del grupo **Componentes** se relacionan con la estrategia seleccionada.

![Búsqueda de instrumento por símbolo y mercado](../../../images/designer-market-panel.png)

El elemento principal de la interfaz de usuario de [Designer](../../designer.md) es la **Cinta**, que se encuentra en la parte superior de la ventana de la aplicación. La cinta permite acceder rápidamente a los comandos necesarios. Los comandos se organizan en grupos lógicos reunidos en pestañas. Para ir a la pestaña deseada, basta con hacer clic en su título (nombre). Cada pestaña está asociada con el tipo de acción que se realiza.

1. La pestaña **Común**, que se abre de forma predeterminada después del inicio, contiene elementos que pueden ser necesarios en la etapa inicial de trabajo. Desde la pestaña **Común**, puede abrir [Configuración de conexión](../connections_settings.md), [Panel de esquemas](schemas.md), [Panel de registros](logs.md), [Carteras](portfolios.md), [Editor de mercados](boards.md), [Creación de un repositorio de datos históricos](../market_data_storage/getting_started.md). Además, en la pestaña **Común** puede añadir, abrir, eliminar, importar y exportar estrategias. Si desea compartir su estrategia con la comunidad, puede hacerlo haciendo clic en el botón *Publicar*. El botón adyacente, *Estrategias disponibles*, abre algoritmos publicados por usted y otros usuarios. A la derecha hay botones de servicio para llamar la ayuda y para contactarnos. Puede reportar un problema o escribirnos en el chat de Telegram.

![Designer cinta 00](../../../images/designer-tape-00.png)

2. La pestaña **Prueba histórica** se abre automáticamente al seleccionar una estrategia en el panel [Esquemas](schemas.md). La pestaña **Prueba histórica** contiene los elementos principales para crear, depurar, probar y optimizar estrategias ([Creación de una estrategia](../strategies/using_visual_designer.md), [Ejemplo de pruebas históricas](../backtesting/getting_started.md)). Además, en esta pestaña se inicia la estrategia para la negociación real y se seleccionan los componentes necesarios para su estrategia: gráfico, libro de órdenes, operaciones, etc.

![Designer cinta 01](../../../images/designer-tape-01.png)

3. La pestaña **En vivo** está destinada específicamente a la negociación real. Los detalles de configuración de conexión se describen en [Configuración de conexión](../connections_settings.md). La negociación real con [Designer](../../designer.md) se describe en [Negociación en vivo](../live_execution/getting_started.md).

![Designer cinta 02](../../../images/designer-tape-02.png)

4. La pestaña **Nube**. [Designer](../../designer.md) está diseñado para trabajar con servicios en la nube. El botón **Tareas** muestra las *tareas en la nube* completadas, y el botón **Instrumentos**, los instrumentos disponibles en la nube. En el grupo **Remotamente**, un interruptor activa el control remoto de las estrategias mediante el bot de Telegram ([Panel de control](../../telegram_services/control_panel.md)), y el botón **Canales** abre la lista de canales de Telegram a los que Designer envía mensajes. El control remoto no se activa en el modo sin conexión y, mientras el perfil no esté activado en el bot de Telegram, Designer propondrá ir al bot y abrirá su página.

![Designer cinta 03](../../../images/designer-tape-03.png)

En macOS, los comandos principales de [Designer](../../designer.md) se duplican en la barra de menús del sistema: creación y apertura de estrategias, paneles, conexión, configuración, compilación, depuración y ayuda con la ventana **Acerca del programa**.

## Véase también

[Espacio de trabajo](workspace.md)
