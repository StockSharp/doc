# Gráfico

![Designer Panel de gráficos 00](../../../../../../images/designer-panel-graphics-00.png)

El cubo **Panel de gráfico** envía datos a un área del panel [Gráfico](../../../../user_interface/components/chart.md). Seleccione el cubo y abra **Configuraciones avanzadas**. Las series aparecen en el grupo **Elementos del gráfico**.

Haga clic en **Añadir** (+) en la fila de velas, indicadores, órdenes u operaciones. Conecte la fuente de datos a la nueva entrada del cubo.

![Añadir una serie](../../../../../../images/designer-panel-graphics-01.png)

Seleccione una serie en su fila y haga clic en **Propiedades**. Haga clic en **OK** para aplicar los cambios.

![Configuración de una serie del gráfico](../../../../../../images/designer-panel-graphics-03.png)

Seleccione una serie y haga clic en **Eliminar** (×). Se eliminan la entrada de la serie y su conexión.

![Eliminar la serie seleccionada](../../../../../../images/designer-panel-graphics-02.png)

Las filas horizontal y vertical muestran cuántos ejes hay en cada dirección. Haga clic en el lápiz (**Editar**) para abrir la lista de ejes. Haga clic en la flecha circular (**Reiniciar**) para quitar los ejes adicionales y conservar el predeterminado.

![Designer Panel de gráficos 04](../../../../../../images/designer-panel-graphics-04.png)

El panel [Gráfico](../../../../user_interface/components/chart.md) muestra todos los datos recibidos en los cubos **Panel de gráfico**. Para distintas series de velas, debe tomar distintos cubos **Panel de gráfico**. Así, los gráficos se colocarán uno encima de otro, pero en cada uno solo se mostrarán los elementos gráficos correspondientes (serie de velas, indicador, operaciones, etc.). El ejemplo muestra que el gráfico superior muestra velas, dos indicadores y operaciones, que corresponden a cuatro parámetros de entrada del cubo superior. En el gráfico inferior solo se muestran velas. Para más información sobre el panel [Gráfico](../../../../user_interface/components/chart.md), vea la sección [Gráfico](../../../../user_interface/components/chart.md).

## Cómo conectar la primera serie

En el **Panel de gráfico**, añada una serie de velas. Conecte la salida **Velas** con la entrada que se haya generado y abra el componente **Gráfico**. Una vez iniciada la aplicación, posicione el cursor sobre una vela específica. En la leyenda, verifique los valores de apertura, máximo, mínimo, cierre y volumen contra [los datos de este intervalo](../../schema_samples/display_candles_on_chart.md).

![Hora, precios y volumen en la leyenda de la vela](../../../../../../images/designer-candle-legend.png)

## Contenido recomendado

[Cruce](crossing.md)
