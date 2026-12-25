# Uso de bloques

## ¿Cómo construir la primera rama?

Busque **Velas** en el panel y mueva el bloque al lienzo. Añada un **Indicador**, seleccione su tipo y periodo. Conecte la salida de la vela con la entrada del indicador. Pase el cursor sobre cada conector y verifique los tipos. Para la verificación, no es necesario conectar comandos de negociación.

![Salida de velas y entrada del indicador en el lienzo](../../../images/designer-palette-connection.png)

El uso de bloques no requiere habilidades de programación. El proceso de creación de una estrategia consiste en combinar bloques y conexiones (líneas), representando visualmente todo el flujo de trabajo.

Puede añadir una nueva estrategia pulsando el botón **Añadir** ![Designer Panel de circuitos 01](../../../images/designer-panel-circuits-01-button.png) en la pestaña **Común** y eligiendo **Estrategia**. O bien haciendo clic con el botón derecho en la carpeta **Backtest** del panel **Esquema** y pulsando el botón **Añadir** ![Designer Panel de circuitos 01](../../../images/designer-panel-circuits-01-button.png) en el menú desplegable:

![Designer Creación de una estrategia 00](../../../images/designer-creation-of-strategy-00.png)

Después de pulsar el botón **Añadir** ![Designer Panel de circuitos 01](../../../images/designer-panel-circuits-01-button.png), aparecerá una ventana con la elección del tipo de contenido sobre el que crear la estrategia:

![Designer Creación de una estrategia 02](../../../images/designer-creation-of-strategy-02.png)

Para crear una estrategia a partir de bloques, debe seleccionar la pestaña **Esquema**. También puede elegir una plantilla que se usará como esquema inicial.

Después de pulsar **Aceptar**, aparecerá una nueva estrategia en la carpeta **Backtest** del panel **Esquema**. En el espacio de trabajo aparecerá una nueva pestaña con la estrategia y, al cambiar a ella, la pestaña **Prueba histórica** se abrirá automáticamente en la cinta. En el panel **Esquema**, al hacer clic con el botón derecho en la estrategia, se abre un menú que permite, entre otras acciones, renombrar la estrategia.

![Designer Creación de una estrategia 01](../../../images/designer-creation-of-strategy-01.png)

La pestaña de estrategia consta del panel **Esquema** ([Diseñador de estrategias](using_visual_designer/diagram_panel.md)), así como de otras pestañas que representan los [componentes gráficos](../user_interface/components.md) de la estrategia, necesarios para mostrar los resultados de la prueba de la estrategia creada en el área **Esquema**. La información detallada sobre las pruebas de estrategias se describe en la sección [Ejemplo de pruebas históricas](../backtesting/getting_started.md).

## Conectar dos indicadores a una misma fuente de datos

En una nueva hoja, añada **Velas** y dos instancias de **Indicador**. Para cada uno, elija SMA. Establezca los períodos en 10 y 80 respectivamente. Dibuje una conexión separada desde la salida de una vela hasta la entrada de cada indicador. El segundo promedio móvil debe calcularse sobre la misma vela, por lo que no conecte la entrada del segundo SMA a la salida de la primera vela.

![Conexiones independientes de m5 a SMA 10 y SMA 80](../../../images/designer-sma-shared-candle.png)

Seleccione cada indicador y revise el periodo en sus propiedades. Compruebe [paso a paso cómo se transmiten las velas](../backtesting/debugging/step_by_step_execution.md). Si deja las salidas de los indicadores sin conectar, el diagrama permite comprobar los cálculos sin enviar órdenes.

## Véase también

[Diseñador de estrategias](using_visual_designer/diagram_panel.md)
