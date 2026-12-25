# Uso de C#

La creación de estrategias desde código está pensada para usuarios que prefieren trabajar con código C#. Estas estrategias, a diferencia de los diagramas, no están limitadas en capacidades, y puede describirse cualquier algoritmo.

El proceso de creación de una estrategia se realiza directamente en [Designer](../../../designer.md) o en un entorno de desarrollo **C#** (los más populares son **Visual Studio** y **JetBrains Rider**), usando una biblioteca para el desarrollo profesional de robots de negociación en **C#** y la [API](../../../api.md).

Puede añadir una nueva estrategia pulsando el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png) en la pestaña **Común** y eligiendo **Estrategia**. O bien haciendo clic con el botón derecho en la carpeta **Backtest** del panel **Esquema** y pulsando el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png) en el menú desplegable:

![Designer Creación de una estrategia 00](../../../../images/designer-creation-of-strategy-00.png)

Después de pulsar el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png), aparecerá una ventana con la elección del tipo de contenido para crear la estrategia:

![Designer creación de elemento con código fuente 00](../../../../images/designer-creation-of-element-containing-source-code-00.png)

Para crear una estrategia desde código C#, debe seleccionar la segunda pestaña. También puede elegir una plantilla que se usará como código inicial.

Después de pulsar **Aceptar**, aparecerá una nueva estrategia en la carpeta **Backtest** del panel **Esquema**, igual que al crear una estrategia desde [diagramas](../using_visual_designer.md). Las acciones para eliminar o renombrar la estrategia son similares.

Pero en lugar de un diagrama, se mostrará un editor de código C#:

![Designer creación de elemento con código fuente 01](../../../../images/designer-creation-of-element-containing-source-code-01.png)

La [guía del editor y el depurador](editor.md) explica cómo ejecutar una estrategia paso a paso con datos históricos e inspeccionar sus variables.

La pestaña del editor de código consta de los paneles **Código fuente** y **Lista de errores**. El panel **Código fuente** contiene el propio editor de código C#. En la parte superior hay una barra de herramientas donde puede activar o desactivar el resaltado de elementos como **Línea actual**, **Número de línea**, etc. Para aumentar el tamaño de fuente, puede usar la combinación CTRL+MouseWheel.

El panel **Lista de errores** es una tabla con la lista de errores en el código; al hacer doble clic en una fila, el cursor se moverá automáticamente en el panel **Código fuente** a la ubicación del error. Además, los errores y advertencias de compilación se subrayan con una línea ondulada directamente en el texto del código.

Al modificar el código, aparece el icono ![Designer Creación del cubo con código fuente 03](../../../../images/designer-creation-of-element-containing-source-code-03.png) en la esquina inferior derecha de la **Lista de errores**. Indica que la compilación anterior ha quedado desactualizada. Designer compila el código automáticamente tras una pausa en la edición. El icono desaparece al compilar correctamente.

La ejecución de la estrategia en [prueba histórica](../../backtesting/user_interface.md), en [modo en vivo](../../live_execution/getting_started.md) y otras operaciones son similares a las de una estrategia creada a partir de diagramas.
