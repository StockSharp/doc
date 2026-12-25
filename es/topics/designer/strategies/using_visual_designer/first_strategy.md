# Primera estrategia

Para crear esquemas de estrategias y elementos compuestos, y probar las estrategias obtenidas con datos históricos, puede usar un ejemplo de estrategia de media móvil (SMA). Permite recorrer un ciclo completo desde la creación de una estrategia hasta su prueba y depuración. La estrategia de media móvil (SMA) se encuentra en la carpeta **Backtest** del panel **Esquemas**.

1. Cree una nueva estrategia a partir de cubos como se describe en [Uso de código](../using_code.md). Para añadir una nueva estrategia, haga clic en el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01.png) en la pestaña **Común** y seleccione **Estrategia**. O haga clic con el botón derecho en la carpeta **Backtest** del panel **Esquemas** y haga clic en el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01.png) en el menú desplegable.

![Designer Creación de una estrategia 00](../../../../images/designer-creation-of-strategy-00.png)

Después de hacer clic en el botón **Añadir** ![Designer Panel de circuitos 01](../../../../images/designer-panel-circuits-01.png) en la carpeta **Backtest** del panel **Esquemas**, aparecerá una nueva estrategia. En el espacio de trabajo aparece una nueva pestaña con la estrategia; al cambiar a ella, la pestaña **Backtest** se abrirá automáticamente en la cinta. El nombre de la estrategia se cambia con la opción **Renombrar** del menú contextual del panel **Esquemas**, y la breve descripción se introduce directamente en la columna **Descripción** de este panel.

![Designer Creación de una estrategia 01](../../../../images/designer-creation-of-strategy-01.png)

2. Abra **Paleta** y **Parámetros de elemento** en la pestaña del esquema. Si un panel está contraído en un borde, haga clic en su pestaña lateral y luego en la chincheta del encabezado para mantenerlo abierto.

   ![Botones de fijación en los paneles del esquema](../../../../images/designer-algorithm-creation-of-elements-13.png)

![Designer Creación algorítmica de cubos 00](../../../../images/designer-algorithm-creation-of-elements-00.png)

3. La esencia de la estrategia de media móvil (SMA) es la siguiente:

- Hay dos medias móviles con distintos períodos de cálculo: una SMA larga y una SMA corta. En el ejemplo, el cubo [Indicador](elements/common/indicator.md) de la SMA larga se llama **SMA larga** y tiene un período de 80 velas; la SMA corta se llama **SMA corta** y tiene un período de 10 velas.
- Cuando una media móvil corta cruza una larga de abajo hacia arriba, se abre una posición larga.
- Cuando una media móvil corta cruza una larga de arriba hacia abajo, se abre una posición corta.
- Si hay una posición opuesta en el momento de recibir una señal para abrir una posición, se revierte la posición.

4. Para todas las estrategias se necesita un instrumento y una cartera, que se usarán para las operaciones. Debe añadirlos desde el panel **Paleta** al panel **Diseñador**. En el ejemplo, el cubo [Variable](elements/data_sources/variable.md) con el tipo **Instrumento** se llama **Instrumento**, y el cubo [Variable](elements/data_sources/variable.md) con el tipo **Cartera** se llama **Cartera**. Los cubos **Instrumento** y **Cartera** tienen marcada de forma predeterminada la casilla **Parámetros**, que se encuentra en la configuración avanzada del cubo (enlace **Configuraciones avanzadas** del panel **Parámetros de elemento**). Cuando la casilla está seleccionada, el cubo tomará el valor de la configuración de la estrategia. Si no selecciona la casilla, debe introducir manualmente los valores de instrumento y cartera. Si deja vacío el campo **Valor** del cubo [Variable](elements/data_sources/variable.md) y no marca la casilla de parámetros, durante las pruebas la estrategia generará un error por el valor no establecido del cubo [Variable](elements/data_sources/variable.md).

![Designer Creación algorítmica de cubos 01](../../../../images/designer-algorithm-creation-of-elements-01.png)

Si necesita usar varios instrumentos o carteras en la estrategia, para cada cubo debe desmarcar la casilla **Parámetros** y establecer el valor del instrumento o cartera.

![Designer Creación algorítmica de cubos 02](../../../../images/designer-algorithm-creation-of-elements-02.png)

![Designer Creación algorítmica de cubos 03](../../../../images/designer-algorithm-creation-of-elements-03.png)

5. Después de añadir el instrumento y la cartera, debe añadir dos cubos [Indicador](elements/common/indicator.md), seleccionar el tipo SMA, nombrar el primero **SMA larga** y establecer el período de 80 velas; nombrar el segundo **SMA corta** y establecer el período de 10 velas.

![Designer Creación algorítmica de cubos 04](../../../../images/designer-algorithm-creation-of-elements-04.png)

6. Para que los indicadores funcionen, páseles una serie de velas. Para ello, cree el cubo [Velas](elements/data_sources/candles.md). En el ejemplo, se usan solo velas formadas con un marco temporal de 5 minutos.

![Designer Creación algorítmica de cubos 05](../../../../images/designer-algorithm-creation-of-elements-05.png)

7. Después de añadir los indicadores, debe añadir dos cubos que definen los cruces de los indicadores. Estos son los cubos [Cruce](elements/common/crossing.md) de los elementos compuestos. El primer cubo se llama **Cruce alcista**. Define el cruce de abajo hacia arriba. El indicador **SMA corta** se pasa a la entrada superior del cubo, y el indicador **SMA larga** a la entrada inferior. El operador CurrComparison se establece en un valor mayor, y el operador PrevComparison se establece en menor o igual. El segundo cubo se llama **Cruce bajista**; define el cruce de arriba hacia abajo. El indicador **SMA corta** se pasa a la entrada superior del cubo, y el indicador **SMA larga** a la entrada inferior. El operador CurrComparison se establece en un valor menor, y el operador PrevComparison se establece en mayor o igual.

![Designer Creación algorítmica de cubos 06](../../../../images/designer-algorithm-creation-of-elements-06.png)

8. Añada [Gráfico](elements/common/chart.md) para mostrar visualmente velas, indicadores y operaciones. Añada al [Gráfico](elements/common/chart.md) elementos de visualización para velas, dos indicadores y operaciones.

![Designer Creación algorítmica de cubos 07](../../../../images/designer-algorithm-creation-of-elements-07.png)

9. Como fuente de operaciones para mostrar en el gráfico se usa el cubo **Operaciones** de la estrategia. En el ejemplo se llama **Operaciones por estrategia**.

![Designer Creación algorítmica de cubos 08](../../../../images/designer-algorithm-creation-of-elements-08.png)

10. Para abrir una posición, añada dos cubos [Registrar orden](elements/orders/register.md). El primer cubo es para comprar con una orden de mercado. A la entrada de este cubo se pasan: **Instrumento**, la señal de apertura de posición desde el cubo de cruce **Cruce alcista**, **Cartera** y el volumen de la orden. El segundo cubo es para vender con una orden de mercado. A la entrada de este cubo se pasan: **Instrumento**, la señal de apertura de posición desde el cubo de cruce **Cruce bajista**, **Cartera** y el volumen de la orden.

![Designer Creación algorítmica de cubos 09](../../../../images/designer-algorithm-creation-of-elements-09.png)

11. Al conectar los elementos anteriores con líneas ([Líneas](lines.md)), se obtiene un esquema sin tener en cuenta la posición actual de la estrategia. En tal condición, acumulará una cantidad excesiva de lotes.

![Designer Creación algorítmica de cubos 10](../../../../images/designer-algorithm-creation-of-elements-10.png)

Para controlar la posición, debe añadir el cubo [Posición](elements/positions/current.md), a cuya entrada se pasan **Instrumento** y **Cartera**.

![Designer Creación algorítmica de cubos 11](../../../../images/designer-algorithm-creation-of-elements-11.png)

Para procesar la posición actual, puede usar el esquema listo descrito en [Obtener posición actual](schema_samples/get_current_position.md). Este esquema determina el valor real del volumen de orden requerido. Si la posición debe revertirse, devuelve el doble del valor de la cartera.

12. Como resultado, la estrategia completada se ve así:

![Designer Creación algorítmica de cubos 12](../../../../images/designer-algorithm-creation-of-elements-12.png)

## Cerrar o invertir una posición con una señal

Deje el origen de la señal sin cambios y realice dos ensayos históricos con una posición inicial nula. Abra una posición larga de una unidad. Cuando ocurra la próxima señal inversa, compara las dos condiciones del bloque [Modificar Posición](elements/positions/modify.md).

| Condición | Volumen de ventas | Posición nueva |
|---|---:|---:|
| Cierre | 1 | 0 |
| Invertir | 2 | −1 |

Al invertirse desde +2 hasta -2, el volumen de ventas es de 4. Para verificarlo, tome la posición realmente ejecutada. Antes de reingresar, revise [órdenes activas](elements/positions/current.md).

![Condición de cambio de posición en los ajustes de la orden](../../../../images/designer-exit-condition.png)

## Contenido recomendado

[Elementos compuestos](composite_elements.md)
