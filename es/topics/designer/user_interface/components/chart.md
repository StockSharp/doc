# Gráfico

El componente **Gráfico** contiene todos los cubos **Panel de gráfico** que están en la estrategia. Por ejemplo, si la estrategia usa dos cubos **Panel de gráfico**, en el componente **Gráfico** se muestran 2 gráficos, como en la figura.

![Designer Panel de gráficos 04](../../../../images/designer-panel-graphics-04.png)

La esquina superior izquierda de cada gráfico muestra todos los elementos gráficos añadidos al gráfico. Si desmarca la casilla del elemento gráfico, el elemento se ocultará. Al hacer clic en el icono de engranaje, se abrirá la configuración del elemento gráfico. También puede configurar el elemento gráfico en las propiedades del cubo [Gráfico](../../strategies/using_visual_designer/elements/common/chart.md).

![Configuración de la serie de velas](../../../../images/designer-candle-series-settings.png)

## Elegir cómo representar el precio

Abra el selector de estilos en la barra del gráfico. Las velas y las barras OHLC muestran los cuatro precios de cada periodo. Para comparar cierres sin las mechas de las velas, elija la línea de cierre. También puede representar aperturas, máximos o mínimos, usar un gráfico de área o uno de punto y figura.

![Perfil de clúster de las velas](../../../../images/designer-cluster-profile.png)

Para un gráfico Box, las velas pueden agruparse adicionalmente; el orden de agrupación se establece en los campos: multiplicador del segundo marco temporal, multiplicador del tercer marco temporal.

![Gráfico de cajas con velas agrupadas](../../../../images/designer-box-chart.png)

El botón **Portapapeles (como imagen)** de la barra de botones copia la imagen del gráfico para pegarla en un mensaje o un documento. Un clic derecho en la propia barra de botones abre la lista de sus botones: la casilla desmarcada oculta el botón y la marcada lo vuelve a mostrar; los botones que se muestran se guardan junto con el gráfico. La ventana de configuración del gráfico, la cruz y las teclas de desplazamiento y escala se describen en la sección [Gráfico](../../../terminal/user_interface/components/chart.md) de Terminal.

## Marcar un movimiento del precio

Para revisar una entrada tras la prueba, abra las herramientas de dibujo y marque la entrada, el riesgo y el objetivo. La [guía del gráfico](../../../terminal/user_interface/components/chart.md) explica los canales, niveles de Fibonacci, posiciones y edición de figuras.

Al finalizar una prueba histórica, puede añadir y mover dibujos en el gráfico. Haga doble clic en un dibujo para abrir su configuración. Al iniciar una nueva prueba histórica se borran los dibujos anteriores.

Abra el menú de figuras a la izquierda del gráfico de resultados. Elija ABCD y marque cuatro giros del precio. Puede rodear la entrada con el lápiz o resaltar una parte del movimiento.

[Barra y herramientas de dibujo](../../../api/graphical_user_interface/charts/candle_chart_panel.md)

![Designer elemento gráfico 03](../../../../images/designer-schedule-03.png)

## Inspeccionar una señal entre dos áreas de gráficos

Mueva el oscilador a una zona separada y conecte él con el mismo flujo de velas. Asigne colores de línea y nombres de serie distintos. Arrastre el divisor de zona para aumentar la altura del oscilador. Arrastrar la escala de precios cambia la escala del eje.

Coloque el puntero de la vela y compárese el tiempo en la leyenda con la tabla de operaciones. En el ejemplo, la compra a las 18:26 por 324,91 cae dentro de la vela de cinco minutos que comienza a las 18:25. Si el marcador cierra la línea, oculte temporalmente la serie en la leyenda.

![Velas, medias móviles y ejecuciones en el gráfico](../../../../images/designer-signal-chart.png)

## Contenido recomendado

[Órdenes](orders.md)
