# Informe tridimensional

Los resultados de la optimización pueden verse como un gráfico 3D. Para ello, en el panel de resultados debe cambiar a la pestaña Gráfico:

![Designer Gráfico de optimización 00](../../../images/designer-optimization-chart-00.png)

El gráfico puede mostrarse en una proyección tridimensional, lo que significa que solo puede acomodar 3 dimensiones. Por lo tanto, si la optimización se realiza sobre 4 o más parámetros, para ver los resultados debe cambiar las dimensiones de X e Y.

La dimensión de Z siempre debe ser numérica, a diferencia de X e Y, donde las dimensiones pueden ser, por ejemplo, por [instrumentos](portfolio_optimization.md).

## ¿Cómo leer un punto

Elija dos promedios móviles para los períodos X y Y. Asigne las coordenadas del punto a una fila en la tabla. Modifique solo el indicador del eje Z. En el ejemplo, para el par 15 y 30, la ganancia neta es de 0,36, el máximo beneficio es de 0,51 y la mayor caída es de 0,16. Los valores numéricos de los ejes se ordenan por magnitud, independientemente del orden de las filas.

Mantenga pulsado el botón del mouse izquierdo y arrástrelo para rotar la superficie. Desplace el ratón para acercar y presione **Home** para restaurar la vista inicial. El mismo par de parámetros devuelto −0,32 el día siguiente. Para probar cómo se mantiene el resultado, mantenga los parámetros fijos durante el período de validación.

![Superficie del beneficio neto para dos periodos de medias](../../../images/designer-optimization-surface.png)
