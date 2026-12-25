# Puntos de interrupción

Para añadir un punto de interrupción, seleccione el cubo y haga clic en el botón ![Designer control de depuración 01](../../../../images/designer-debug-01.png)**Añadir punto de interrupción**. Los puntos de interrupción se resaltan con un círculo rojo:

![Designer punto de parada 00](../../../../images/designer-debug-break-points-00.png)

Cuando el punto de interrupción se activa en un elemento, su fondo cambia a rojo claro.
El elemento se resalta automáticamente y en el panel **Parámetros de elemento** se muestran sus propiedades y los valores de los parámetros de entrada y salida.
Si coloca el puntero del ratón sobre el parámetro de entrada o salida, aparece una sugerencia con el valor del parámetro.

![Designer punto de parada 01](../../../../images/designer-debug-break-points-01.png)

Los puntos de interrupción pueden añadirse tanto antes de iniciar el proceso de prueba como durante la prueba de la estrategia sobre historial.

Si hace clic en el botón ![Designer control de depuración 01](../../../../images/designer-debug-01.png)**Puntos de interrupción**, aparecerá una ventana en la que se mostrarán todos los puntos de interrupción. Para cada uno de ellos puede definirse una condición adicional de activación. Por ejemplo, puede establecer el valor **Verdadero** para la señal lógica. En ese caso, el punto de interrupción se detendrá solo si el valor de la señal es **Verdadero**.

![Designer punto de parada 02](../../../../images/designer-stopping-point-02.png)

## Romper en un conector de salida

Haga clic con el botón derecho en el conector de salida pequeño a la derecha del bloque **Velas**. Añada un punto de interrupción y verifique el nombre del bloque y el nombre de salida en la lista. Un marcador rojo indica el punto de interrupción. Durante el ensayo histórico, el bloque resaltado muestra el paso actual.

![Salida de la vela antes de calcular ambas medias](../../../../images/designer-candle-output-breakpoint.png)

Para una salida numérica, abra las propiedades del punto y establezca los límites. Valores mínimos y máximos iguales permiten esperar a un valor único. Estos límites definen la condición de detención del depurador. Los parámetros del bloque se modifican de forma independiente.

## Detenerse en un conector específico

Haga clic derecho en el conector de entrada o salida que desee inspeccionar. Esto le permite distinguir el momento en que el bloque recibe su entrada del momento en que envía el resultado. Ejecute hasta el punto de interrupción, luego elija **Continuar** para esperar al siguiente evento. Haga clic derecho nuevamente en el mismo conector para eliminar solo ese punto de interrupción. Los demás marcadores deberían permanecer en su lugar.

## Contenido recomendado

[Ejecución paso a paso](step_by_step_execution.md)
