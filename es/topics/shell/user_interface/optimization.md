# Optimización

La pestaña **Optimización** elige los parámetros de la estrategia por búsqueda exhaustiva: ejecuta la misma estrategia sobre el mismo historial tantas veces como combinaciones de parámetros resultan y muestra el resultado de cada ejecución.

![Shell optimización](../../../images/shell-optimization-00.png)

La optimización solo está disponible en el área [Emulación](emulation.md). En [Tiempo real](real_time.md) esta pestaña no existe: con una conexión real no hay con qué iterar los parámetros.

## Qué iterar

La tabla de parámetros enumera los parámetros de la estrategia seleccionada que se pueden iterar. Un parámetro participa en la iteración solo si está marcado; para uno marcado se definen el inicio, el fin y el paso. Lo que se puede introducir depende del tipo de parámetro: en un número entero son valores enteros; en uno booleano, solo dos valores.

A la derecha de los botones se definen los límites de la iteración:

| Campo | Qué define |
|---|---|
| **Ejecuciones** | cuántas ejecuciones hacer como máximo; 0, sin límite |
| **Lote** | cuántas ejecuciones realizar a la vez |

El número de combinaciones se recalcula a medida que se marcan los parámetros, por lo que se ve de antemano en qué resultará la iteración.

## Progreso de la iteración

El botón **Optimización** inicia la iteración y **Cancelar** la detiene. La barra de estado indica lo que ocurre: se está planificando la iteración, se están realizando tantas ejecuciones, la iteración se ha detenido después de tantas ejecuciones, la iteración no ha producido ninguna ejecución. La barra de al lado muestra cuánto se ha recorrido.

## Resultado

El resultado se muestra de tres formas a la vez:

- una tabla en la que cada fila es una ejecución con sus valores de parámetros, beneficio final y curva de rentabilidad;
- una superficie según dos parámetros elegidos;
- la misma superficie en forma de mapa de calor.

Al seleccionar una fila de la tabla se muestra la curva de rentabilidad de esa ejecución.

## Cómo diferenciar un ensayo histórico completado de uno interrumpido

Para verificación rápida, establezca la media móvil larga en 80. Marque solo la corta y configure el rango desde 10 hasta 40 con un paso de 10. Esto dará como resultado cuatro combinaciones. Establezca **Lote** en 1 para que los valores se verifiquen secuencialmente. Cambiar el tamaño del lote no afecta el número de combinaciones.

Detenga el ensayo histórico durante la segunda pasada. Al lado de la tabla, se ve cuántas variantes han sido calculadas completamente. En este ejemplo, una de cuatro calculaciones ha sido completada.

![Período de la media móvil corta de 10 a 40 en pasos de 10](../../../images/shell-optimization-stop-settings.png)

En la pestaña **Resultados**, la primera variante muestra el 100% en la columna **Progreso**, mientras que la segunda se queda atascada en un 14%. El porcentaje depende del momento en que se presiona **Deshacer**. La fila correspondiente a la segunda variante muestra los resultados solo para la parte de la historia ya procesada.

![Primera prueba terminada y segunda interrumpida](../../../images/shell-optimization-interrupted.png)

Repita la ejecución durante el mismo [período de emulación](emulation.md) sin interrumpirlo. Con un promedio móvil corto de 20 velas, el máximo beneficio fue de 5 423,12 en el momento de la interrupción. Al finalizar la ejecución completa alcanzó 17 269,92. El beneficio neto al final de esa ejecución fue de 10 340,55.

Compare la misma métrica entre ejecuciones completadas. De las cuatro variantes, el período 30 produjo la mayor utilidad neta, 16 338,83.

## Cómo comparar dos medias móviles

Abra [ejemplo de SMA en la historia de Binance](emulation.md). Para la selección de parámetros, especifique **De** y **Hasta** como 1 de marzo y 16 de marzo de 2024. Para verificación separada, deje el período del 17 al 31 de marzo. Elimine la regla adicional de comisión del ejercicio anterior.

| Parámetro | De | A | Paso | Valores |
|---|---:|---:|---:|---:|
| MA largo | 40 | 120 | 20 | 5 |
| MA Corta | 10 | 30 | 10 | 3 |

1. Marque solo estas dos líneas. Cuando la media móvil corta está por debajo de 40, el par 40 y 40 será incluido. No existen intersecciones entre dos líneas idénticas. Por tanto, limite la media móvil corta a 30.
2. Asegúrese de que el número de iteraciones bajo la tabla se especifique como **15**. Deje el campo **Ejecuciones** en 0 y establezca el campo **Lote** en 1 para la ejecución secuencial.
3. Haga clic en **Optimización**. Espere hasta que finalicen todos los ensayos históricos.

![Intervalos de parámetros de SMA y pruebas de optimización completadas](../../../images/shell-sma-search-00.png)

Desplace la tabla hacia la derecha, ordene la columna **Beneficio neto** de forma descendente y resalte la primera fila. Vuelva al principio de la tabla para leer los períodos. La columna **Máximo beneficio** muestra el valor máximo durante el ensayo histórico. Basándose en esto, puede determinarse un orden alternativo.

Abra **Gráfico** y seleccione la misma métrica **Beneficio neto** para el eje Z. Vaya a **Mapa de calor**. En la fila inferior, encuentre las columnas 80 y 60. Cada celda corresponde a un par de parámetros.

![Beneficio neto según los periodos de las medias larga y corta](../../../images/shell-sma-heatmap-00.png)

## Prueba en otro rango de fechas

Corrija ambos escenarios hasta que se muestren nuevos resultados. Mueva **Hasta** a 31 de marzo, luego **De** a 17 de marzo. Para la media móvil larga, establezca límites en 60 y 80 con un paso de 20. Para la media móvil corta, especifique 30 en ambos campos. Esto dará lugar a dos ensayos históricos. Compare las filas por valores de parámetro, ya que el orden puede cambiar.

![Dos pruebas de validación con el mismo periodo corto](../../../images/shell-sma-validation-00.png)

| Largo / Corto | Beneficio neto en selección | Beneficio neto en validación | Máximo drawdown en validación |
|---|---:|---:|---:|
| 80 / 30 | 7 282,60 | 8 963,50 | 5 686,60 |
| 60 / 30 | 6 980,00 | 4 243,80 | 7 559,00 |

Estos son los valores de la tabla de ensayos históricos específicos de Shell. Solo cambió un periodo, por lo que en esta versión la superficie no tiene eje secundario y el mapa térmico puede quedar vacío. Consulte la pestaña **Resultados**.

Cada ejecución inicia el cálculo de promedios desde cero y sin llevar adelante posiciones de la ejecución anterior. No es posible sumar dos totales para obtener el resultado de un ensayo histórico continuo. En este ejercicio, todo el mes ya ha sido visto en la primera lección sobre emulación. Para una verificación independiente de una nueva estrategia, predetermine un periodo cuyos resultados aún no han sido examinados.

## Contenido recomendado

[Emulación](emulation.md)
