# Gráfico

El componente **Gráfico** permite dibujar velas e indicadores para el instrumento seleccionado.

![Terminal Panel de gráficos 00](../../../../images/terminal-panel-graphics-00.png)

En Avalonia, la barra de herramientas está a la izquierda del gráfico. Si la ventana es baja, sitúe el puntero sobre la barra y desplácese con la rueda. El último botón muestra todo el periodo cargado.

Elija arriba la representación del precio y el intervalo de las velas. **ƒx** abre el menú para añadir elementos. El icono de dos áreas con un signo más añade un área debajo del gráfico, por ejemplo para un indicador.

En el centro encontrará la línea de tendencia, el retroceso de Fibonacci, el lápiz y el resaltador. Pulse el icono de figuras bajo el resaltador para elegir otra herramienta de dibujo.

Pulse **…** en la parte inferior para mostrar la leyenda y la cruz, cambiar la escala, copiar la imagen o guardarla en PNG. Las funciones de negociación dependen de la aplicación.

Use el menú **ƒx** o haga clic con el botón derecho en el área correspondiente del gráfico para añadir velas, indicadores, órdenes u operaciones propias.

La esquina superior izquierda de cada gráfico muestra todos los elementos gráficos añadidos al gráfico. Si desmarca la casilla de un elemento gráfico, ese elemento se oculta.

Al hacer clic en el icono de engranaje, se abre la configuración del elemento gráfico.

![Configuración de la serie de velas](../../../../images/terminal-candle-series-settings.png)

## ¿Cómo cargar velas anteriores?

Haga clic en una zona vacía del gráfico y pulse **Home**. Al llegar al extremo izquierdo de los datos cargados, Terminal pide al proveedor un tramo de historial anterior. Espere la respuesta. Para ver el nuevo inicio, vuelva a pulsar **Home** o arrastre el gráfico hacia la derecha desde un espacio entre velas.

En el gráfico de media hora, la primera fecha visible pasó del 10 de diciembre al 29 de noviembre y, al volver a desplazarse, al 19 de noviembre. Revise las etiquetas del eje temporal y el intervalo de la leyenda. El zoom también cambia la cantidad de velas visibles.

![Velas de treinta minutos tras cargar datos anteriores](../../../../images/terminal-chart-older-history.png)

La tecla **End** vuelve a las velas anteriores. Si el punto de inicio no se mueve, verifique el enfoque del gráfico, la conexión y si la fuente tiene historial anterior. Las líneas de indicadores en las series de datos cargadas pueden aparecer después de las velas, ya que se requiere el periodo completo para su cálculo.

## Configuración de series de indicadores y área del gráfico

Abra el engranaje en la leyenda. Comience con el período y el color de la línea. Para campos adicionales, active **Configuraciones avanzadas**. Dos instancias del mismo indicador se pueden distinguir por el período en la etiqueta y el color.

![Periodo y color de una de las dos medias móviles](../../../../images/terminal-indicator-basic.png)

Ajuste la altura del área entre gráficos. Arrastrar la escala de precios modifica la escala vertical. Para comparar temporalmente series, desmarque el elemento de leyenda. Para restaurar la línea, marque nuevamente el mismo elemento de leyenda sin reconfigurar.

## Negociación desde el gráfico

Desde el gráfico se pueden registrar, mover y cancelar órdenes. Primero se activa el interruptor **Colocar órdenes desde el gráfico** del menú **…** y, en su configuración desplegable, se indican el **Instrumento**, la **Cartera** y el volumen de la orden.

- Una orden de compra se registra con la combinación **Ctrl+botón izquierdo del ratón** sobre un precio del gráfico, y una orden de venta, con **Ctrl+botón derecho del ratón**.
- Las órdenes activas propias se dibujan en el gráfico como líneas en sus precios. Una línea se puede arrastrar a otro precio y la orden se moverá; la cruz junto a la línea cancela la orden. El botón **Cancelar órdenes** cancela todas las órdenes del gráfico.
- El botón **Mostrar el panel de entrada de órdenes rápidas** muestra sobre el gráfico un panel con los botones **Vender** al mejor precio de compra y **Comprar** al mejor precio de venta, el spread entre ellos y el volumen de la orden. El panel se puede arrastrar a cualquier lugar del gráfico.

![Terminal Panel de gráficos 01](../../../../images/terminal-panel-graphics-01.png)

> [!WARNING]
> Las órdenes desde el gráfico se envían directamente al mercado sin confirmación. Ocultar el panel de entrada rápido mantiene habilitada la operación con el ratón. Después de la verificación, desmarque la bandera **Colocar órdenes desde el gráfico** y verifique la lista de órdenes activas.

## Configuración del gráfico

El botón **Configuraciones** del menú **…** abre la ventana de configuración de todo el gráfico: desplazamiento automático y escala automática, leyenda, área de visualización, cruz, descripción emergente, valores en los ejes, estadísticas de FPS y la zona horaria con la que se rotula la escala de tiempo.

Haga clic con el botón derecho en el panel para ocultar o mostrar los botones adicionales. El gráfico mantiene esta configuración.

El botón **Portapapeles (como imagen)** copia la imagen del gráfico para pegarla en un mensaje o un documento. Un clic derecho en un elemento del gráfico abre un menú con las opciones **Parámetros de elemento…** y **Eliminar**; en el menú del área del gráfico están **Configuraciones → Área del gráfico…** y **Quitar panel**. El panel situado debajo del gráfico también se cierra con la cruz de su título.

El gráfico se desplaza con las flechas **←** y **→**, las teclas **Home** y **End** van al principio y al final de los datos, y **+** y **−** cambian la escala.

La rueda del ratón cambia la escala alrededor del puntero. Mantén pulsada **Mayús** al girar la rueda para desplazar el intervalo de tiempo o **Ctrl** para desplazar el rango de precios. Arrastra desde una zona libre del gráfico con el botón izquierdo para mover la vista en ambos ejes.

Haz doble clic en una zona libre del gráfico o en el eje de tiempo para mostrar todos los datos cargados. Haz doble clic en el eje de precios para ajustarlo a los datos visibles y conservar el intervalo de tiempo.

![Terminal Panel de gráficos 02](../../../../images/terminal-panel-graphics-02.png)

## Elegir cómo representar el precio

Abra el selector de estilos en la barra del gráfico. Las velas y las barras OHLC muestran los cuatro precios de cada periodo. Para comparar cierres sin las mechas de las velas, elija la línea de cierre. También puede representar aperturas, máximos o mínimos, usar un gráfico de área o uno de punto y figura.

Para usar el gráfico de caja o el perfil de clúster, activa **Perfil de volumen** al añadir la serie de velas. Al construir las velas a partir de operaciones, la serie incluirá el volumen de cada nivel de precio.

![Estilos de velas en Terminal](../../../../images/designer-schedule-04.png)

Para un gráfico Box, las velas también se pueden agrupar; el orden de agrupación se establece en los campos: multiplicador del segundo marco temporal y multiplicador del tercer marco temporal.

![Agrupación del gráfico de caja](../../../../images/designer-schedule-05.png)

## Marcar un movimiento del precio

Abra las **Herramientas de dibujo** en la barra del gráfico. Coloque todos los puntos de una figura en el mismo panel. Si hay un indicador debajo del gráfico de precios, termine la figura en el panel de precios.

- **Canal paralelo.** Marque dos mínimos para trazar el primer límite. Pulse en un máximo para fijar la anchura del canal. Para dibujar un límite horizontal, elija el canal con un lado plano.
- **Retroceso de Fibonacci.** Marque el inicio y el fin del movimiento. Para una extensión, sitúe el tercer punto al final del retroceso. El menú también incluye zonas temporales, arcos, círculos y cuñas.
- **Posición larga o corta.** Marque entrada, nivel de riesgo y objetivo. La figura indica la relación entre riesgo y beneficio potencial. Dibujarla no envía órdenes.

En este gráfico de un minuto de `BTCUSDT@BNBFT`, el canal de la izquierda marca una subida. A la derecha, el objetivo de la posición larga está 1,5 veces más lejos de la entrada que el nivel de riesgo.

![Canal paralelo y zonas de riesgo y beneficio sobre las velas](../../../../images/chart-channel-risk.png)

Cambie la misma serie a una línea de cierre. Marque el inicio de una caída y luego su mínimo. El nivel del 50 % queda a medio camino entre ambos precios.

![Niveles de retroceso de Fibonacci sobre la línea de cierre](../../../../images/chart-close-fibonacci.png)

### Patrones y puntos de anclaje

Elija **ABCD** entre los patrones armónicos. Marque cuatro giros del precio en el orden A, B, C y D. Para **XABCD**, empiece por X. El triángulo de Elliott necesita seis puntos, de 0 a E. Coloque todos los puntos de cada figura en la misma área.

![Los cuatro puntos de ABCD con la goma de borrar activa a la izquierda](../../../../images/gui-chart-panel-tools.png)

En **Fibonacci**, seleccione los círculos. El primer punto fija el centro y el segundo, el radio exterior. Para un sector, marque el centro y los dos lados del ángulo. En un arco, señale los extremos y ajuste la curvatura con el tercer punto.

![Círculos de Fibonacci a la izquierda y sector a la derecha](../../../../images/chart-fibonacci-circles.png)

### Dibujar a mano alzada y borrar

Arrastre el lápiz con el botón izquierdo pulsado. El resaltador deja un trazo translúcido que permite ver las velas. Para una polilínea, marque los vértices y pulse **Enter**.

![Máximos resaltados y mínimos trazados con el lápiz](../../../../images/chart-freehand.png)

Haga clic con la goma sobre una línea o arrástrela por varios dibujos. Pulse **Esc** para salir. La papelera borra todos los dibujos editables. Bloquee los que quiera conservar en la lista de dibujos. **Ctrl+Z** recupera todo el grupo de una vez y **Ctrl+Y** repite el borrado.

### Editar un dibujo

Seleccione la figura y arrastre un punto de anclaje. Haga doble clic para abrir los parámetros. En la lista de dibujos puede encontrar figuras superpuestas, ocultarlas, bloquearlas o duplicarlas.

**Esc** cancela el trazado en curso. **Delete** elimina la selección.

![Dibujos en el gráfico de Terminal](../../../../images/terminal-chart-annotations.png)

## Véase también

[Órdenes](../../../designer/user_interface/components/orders.md)
