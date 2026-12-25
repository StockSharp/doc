# Panel de registros

Para simplificar el monitoreo del funcionamiento del programa, existe un panel especial **Registros**. Este panel muestra mensajes de todas las fuentes, estrategias y conexiones. En el panel **Registros**, la anidación de fuentes se muestra como un árbol. Cada nodo padre contiene mensajes de todas las fuentes anidadas, y así sucesivamente hasta el nivel más bajo. Para las estrategias, esta jerarquía permite ver estrategias hijas. Para abrir el panel **Registros**, debe pulsar el botón **Registros** en la pestaña **Común**.

![Designer Panel de registros 01](../../../images/designer-panel-logs-01.png)

## Cómo encontrar la causa de un inicio fallido

Recuerde la hora de inicio. En el árbol de registro, seleccione una estrategia específica y active los errores. Busque el primer mensaje tras el arranque. Por ejemplo, si la fecha de la orden es incorrecta, ajuste el inicio y final del periodo, luego vuelva a ejecutar el cálculo. El registro anterior permanece en el registro, por lo que verifique la hora de la nueva intento. Una tabla de operaciones vacía no indica un error por sí sola.

![Error en el registro de la estrategia seleccionada](../../../images/designer-strategy-log.png)

## Véase también

[Carteras](portfolios.md)
