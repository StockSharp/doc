# Gráfico

El panel **Gráfico** muestra las velas de cualquier instrumento que haya en el almacenamiento. Se abre con la opción **Datos del mercado → Gráfico** o con el botón **Gráfico** de la barra de comandos.

En la línea situada encima del gráfico se eligen el **Instrumento** y el período (la fecha de inicio y la de fin) y después se pulsa **Buscar**. Las velas se leen del almacenamiento y se dibujan a medida que se leen; **Detener** interrumpe la lectura, y la línea junto a los botones muestra cómo avanza el trabajo.

![Hydra gráfico 00](../../../images/hydra-chart-pane-00.png)

Debajo hay un gráfico completo, igual que en [Terminal](../../terminal/user_interface/components/chart.md): con barra de botones, estilos de velas, indicadores y dibujo. Al gráfico se le puede añadir un [indicador](view_and_export/indicators.md), y el botón **Detener dibujo** detiene el dibujo prolongado de un período grande.

## Compare el gráfico con la tabla

Seleccione el mismo código, fecha y intervalo que al ver [velas](view_and_export/candles.md). Pase el cursor sobre una vela y compárese el tiempo de apertura, los cuatro precios y el volumen con una fila en la tabla. Si el orden de la tabla ha sido modificado, busque la fila por tiempo.

![Velas y volumen de BTCUSDT con un eje temporal común](../../../images/hydra-intraday-chart-volume.png)

Para dar más espacio al precio, arrastre el divisor entre las áreas más allá de la línea corta en el centro. La casilla de verificación en la leyenda oculta una serie, pero no modifica la altura del área.

## Véase también

[Generación de velas](candles_generation.md)

[Ver datos de mercado](view_and_export.md)
