# Emulación

Para el primer ensayo histórico, abra **Emulación**. Shell leerá la historia desde disco y simulará las ejecuciones de órdenes. No es necesario tener conexión con un broker.

## Parámetros de la ejecución

1. Haga clic en **+** y elija la estrategia SMA. Para su lógica, puede [abrir el modelo de código y comenzar el depurador](../create_strategy.md).
2. Abra el engranaje en la línea de estrategia. En la sección **Configuraciones → Parámetros**, establezca el instrumento en `BTCUSDT@BNBFT`, el portafolio en `backtest`, el volumen en 1, velas con intervalos de 15 minutos, y promedios móviles sobre 30 y 80 velas. Si solo se ve parte de la lista, arrastre la frontera del panel superior hacia arriba.
3. Abra la pestaña **Historia**. Seleccione el período del 1 de marzo al 31 de marzo de 2024. En la construcción con formato de fecha americano, el 2 de marzo aparece como `3/2/2024`. Verifique la fecha utilizando el calendario situado a la derecha del campo.

![Cartera, volumen, intervalo de velas y periodos de SMA](../../../images/shell-emulation-settings.png)

## Dónde encontrar datos históricos

Para el ejemplo, se utiliza [StockSharp.Samples.HistoryData 5.0.3](https://www.nuget.org/packages/StockSharp.Samples.HistoryData/5.0.3). Si Shell insertó la ruta a este paquete durante la primera ejecución, manténgala como está. Si moviste el programa a otra computadora, verifica la presencia de los datos allí.

Dentro de `HistoryData` deben estar `B/BTCUSDT@BNBFT/2024_03_01` y las carpetas de los días siguientes de marzo. Seleccione **HistoryData** como directorio raíz y **Binary** como formato de datos. Compruebe las dos partes del identificador, incluido el código de mercado después de `@`. El conjunto contiene velas de un minuto y operaciones. No hace falta un archivo para cada intervalo.

![Carpeta de datos históricos, intervalo de marzo y formato binario](../../../images/shell-sma-history-00.png)

| Parámetro | Qué define |
|---|---|
| **Ruta del historial** | carpeta de la que la ejecución lee velas y ticks |
| **De**, **Hasta** | límites del período de ensayo histórico. En el ejemplo del 1 de marzo al 31 de marzo, el cálculo finaliza a las 00:00 UTC del 31 de marzo. Para incluir todo el día del 31 de marzo, establezca la frontera superior en 1 de abril |
| **Formato de almacenamiento** | de qué forma está el historial en el disco |
| **Emparejar al tocar** | la condición para la ejecución de una orden limitada al tocar su precio |
| **Verificar el estado del mercado** | permite verificar el estado del mercado al momento de enviar una orden |
| **Retraso** | cuánto tiempo de modelo pasarán antes de procesar la orden |

## Pruebe el modelo de ejecución con una orden

![Ajustes del modelo de ejecución de la simulación](../../../images/shell-model-parameters.png)

Para verificar **Emparejar al tocar**, debe existir ya una orden límite en la cola. En el ejemplo, ofertas en el libro de órdenes son de 99 y ofertas de compra de 101. Una orden límite de una unidad a 100 permanece en la cola. Un segundo después, se produce una ejecución a 100, y otro segundo después, se produce una ejecución a 99.

| Condición | Cuando se ejecutó una orden de compra a 100 |
| --- | --- |
| Ejecución al tocar el límite activada | En la primera operación, al precio límite |
| Ejecución al tocar el límite desactivada | En la segunda operación, al caer el precio de mercado por debajo del límite |

Si colocas inmediatamente una orden de compra a 101 o 102, se encontrará con una orden de venta a 101 y se ejecutará a 101 en ambos modos. Esta orden es conveniente para probar dos otros ajustes. Cambiélos uno a la vez.

- En el campo **Retraso**, establezca tres segundos. En el ejemplo, la orden se envía a las 00:00:00 UTC. El siguiente evento en la historia llega cinco segundos después. La ejecución en **Mis operaciones** tiene una hora de 00:00:03 UTC. El retraso se mide en tiempo de simulación.
- Habilite **Verificar el estado de negociación**. Si los datos de nivel 1 informan una suspensión de negociación para el instrumento antes de la presentación de la orden, el emulador rechaza la orden. Abra **Órdenes** y verifique el motivo del rechazo. Este test requiere datos históricos que incluyan mensajes de estado del instrumento.

## Ejecución

Pulse el botón verde de inicio. En la pestaña **Gráfico**, localice el cruce de las medias móviles y compárelo con el marcador de la operación. El precio de ejecución puede diferir del precio de la vela que generó la señal.

![Velas y ejecuciones en los cruces de medias](../../../images/shell-backtest-chart-00.png)

Para una media móvil a largo plazo, se requieren 80 velas cerradas. A un intervalo de 15 minutos, esto equivale a 20 horas de historia continua. Las primeras velas aparecen antes de que la media móvil a largo plazo esté lista. Si no hay operaciones durante todo el período, verifique las fechas, el código del mercado, la carpeta raíz y el formato de almacenamiento de los datos.

## ¿Cómo verificar la ganancia?

Para la reconciliación, tome los resultados de las operaciones cerradas en un instante determinado, agregue la revaluación de la posición abierta y reste una vez la comisión. En el Shell con el panel combinado **Estadísticas · P/L**, la tabla y la curva se muestran lado a lado.

En esta ejecución, **16 254,20 + 245,70 − 161,07 = 16 338,83**. Con un capital inicial de 10 millones, la rentabilidad se redondea a un 0,16%. Al analizar solo las operaciones cerradas se descarta la posición abierta. Para examinar una línea, elimine las otras casillas en la leyenda.

![Beneficio neto y punto final de la curva en el mismo panel](../../../images/shell-backtest-statistics-00.png)

En la compilación del primer video lección con `StockSharp.Studio.Controls.ViewModels 5.0.8`, **Estadísticas** y **P/L** se abren en pestañas separadas. La línea verde muestra el resultado de las operaciones cerradas después de comisiones, **16 254,20 − 161,07 = 16 093,13**. Una serie separada muestra el cambio en el valor de la posición abierta. Compare los valores de la leyenda para la misma fecha, especialmente si la posición final es no nula.

![Curva de resultados de SMA](../../../images/shell-sma-curve-00.png)

## ¿Cómo verificar una ejecución

En **Órdenes**, busque la operación requerida por tiempo y número. Compare el volumen con el resto. Una orden puede ser ejecutada en varias transacciones.

![Primera orden de mercado con volumen, saldo y estado](../../../images/shell-sma-orders-00.png)

En **Mis operaciones** busque el mismo número de orden. Compare el precio y el volumen de cada operación con las marcas en el gráfico.

![Primeras ejecuciones del 2 y 3 de marzo con sus números de orden](../../../images/shell-sma-trades-00.png)

El 2 de marzo a las 06:45, el robot vendió una unidad a 62 209,40. El 3 de marzo a las 06:30 compró dos a 62 083,90. Una cerró la posición corta y la otra abrió una larga. El resultado de la parte cerrada antes de comisiones fue **(62 209,40 − 62 083,90) × 1 = 125,50**. El cero en la fila de la orden de mercado no indica el precio de ejecución.

## ¿Cómo verificar la comisión?

Para la estrategia SMA incorporada, el método `BuiltInStrategies.TryGetCommissionPerTrade` establece una comisión de 4,13 por transacción. En la sección **Comisiones** de las configuraciones del emulador, se especifica el número de **reglas adicionales**. Para 39 transacciones sin reglas adicionales, se cobró una comisión de 39 × 4,13 = 161,07.

1. Haga clic en el lápiz en la fila **Comisiones**. Elija **Operación**, haga clic en **+**, y seleccione la nueva fila.
2. Establezca una comisión absoluta de 1 y un mínimo de cero. Para la regla **Operación**, una ejecución con un volumen de 2 se cuenta una vez. Para cálculos proporcionales al volumen, existe un tipo separado **Operación (volumen)**.
3. Haga clic en **OK** y ejecute la prueba para el mismo mes. Compare el número de ejecuciones, luego la línea **Comisión** en la pestaña **Estadísticas**.

![Comisión fija de una unidad por ejecución](../../../images/shell-sma-commission-00.png)

La cantidad de operaciones se mantuvo en 39. La comisión subió a **39 × (4,13 + 1) = 200,07**. Restablezca las configuraciones originales antes de la siguiente práctica.

## ¿Cómo verificar la regla de riesgo?

Para la SMA con volumen 1, la primera ejecución abre una posición de una unidad. Para pasar de una posición corta a una larga, se requiere la compra de dos unidades. Este ejemplo permite verificar el límite de volumen de **una orden**.

1. Después de la prueba de control, abra **Configuraciones → Riesgos**. En la lista inferior, seleccione **Volumen de la orden** y haga clic en **+**.
2. Establezca el volumen en 2 y la acción **Detener la negociación**. Un valor cero desactiva la comprobación de volumen. Un umbral positivo incluye la frontera misma.

![Detención de la operativa con órdenes de dos unidades o más](../../../images/shell-risk-limit-00.png)

3. Repita la prueba con las configuraciones originales para marzo. En nuestro ensayo histórico, la primera orden de venta se ejecutó. Para los siguientes intentos de compra de dos unidades en la columna **Estado**, apareció **Error**.

![Venta ejecutada y órdenes de inversión rechazadas](../../../images/shell-risk-orders-00.png)

4. Compare **Mis operaciones**, **Posición**, y [el registro](log.md). En lugar de 39 ejecuciones, solo una venta y 38 advertencias quedan. La posición permanece igual a −1. La acción seleccionada no cerró la posición por sí misma.
5. Para volver a las condiciones iniciales, seleccione la regla añadida y haga clic en el cruce rojo a la derecha del signo más. Ejecute nuevamente el ensayo histórico.

## Comparar dos robots de negociación

Haga clic en **+** nuevamente y elija **StairsTrend**. Si solo se ve una fila, arrastre la frontera inferior de la tabla hacia abajo. Para cada robot por separado, verifique el instrumento, el volumen, el intervalo de la vela, las fechas, las comisiones y las reglas de riesgo. Ejecute las filas secuencialmente para obtener los resultados coincidentes.

![Dos ejecuciones independientes con sus contadores](../../../images/shell-two-runs-00.png)

Guarde los resultados de cada ensayo histórico. Luego, ejecute ambas estrategias simultáneamente. Alternar entre sus filas para ver los gráficos y **Mis operaciones**. Con datos iniciales idénticos, las operaciones ejecutadas por cada robot deben coincidir con los resultados separados de su ensayo histórico.

![Resultados de SMA y StairsTrend en el mismo espacio de trabajo](../../../images/shell-simultaneous-check.png)

| Estrategia | Número de operaciones | Posición final | Resultado incluyendo comisión |
| --- | ---: | ---: | ---: |
| SMA con períodos 80 y 30 | 39 | −1 | 16 338,83 |
| StairsTrend con una longitud de secuencia de 3 | 203 | −1 | −2 591,89 |

En dos ensayos históricos concurrentes sobre la historia de marzo, el tiempo, la dirección, el precio y el volumen de cada operación coincidieron con los resultados de los ensayos históricos individuales. Al repetir la prueba, compárese estos campos, incluso si los contadores finales coinciden.

El nombre del portafolio es el mismo en ambas filas, `backtest`. Cada robot en este ejemplo tiene su propio saldo inicial de 10 000 000. Los saldos finales no pueden sumarse como resultados en una cuenta única.

## Generar una señal desde un índice

Seleccione **SMA Index**. En el campo **Expresión del índice**, ingrese `BTCUSDT@BNBFT + TONUSDT@BNBFT`. Para este ejemplo, los datos históricos de ambos contratos deben estar presentes en la misma carpeta y cubrir las mismas fechas.

![Ajustes de SMA Index con la suma de dos precios](../../../images/shell-index-00.png)

Las medias se calculan basándose en la suma de precios. Cuando se detecta una señal, el robot presenta órdenes separadas para cada componente del índice. En **Mis operaciones**, verifique los códigos de órdenes, las fechas y horas, las direcciones y los números de órdenes. En la prueba proporcionada, hubo 94 ejecuciones, dos por cada una de 47 señales. En casos de ejecución parcial, el número de filas por señal puede variar.

![Dos ventas simultáneas con distintos números de orden](../../../images/shell-index-fills-00.png)

Las actualizaciones para dos instrumentos pueden llegar en minutos diferentes. Por ejemplo, el 2 de marzo de 2024, a las 08:02 UTC, los datos de precio estaban disponibles para BTCUSDT, mientras que no existía registro para TONUSDT durante ese minuto. Durante la verificación manual, no sustituya cero por datos faltantes. Para la 80ª vela del índice, la hora de apertura fue 08:15 UTC, el último valor recibido fue a las 08:16, y la estrategia procesó la vela a las 08:17. Asocie las señales con los tiempos de procesamiento y verifique por separado las ejecuciones para cada contrato.

Si las velas se presionan contra el borde superior del gráfico, desmarque la bandera **Operación** en la leyenda. Los precios de dos contratos difieren significativamente, y los marcadores de operaciones participan en el cálculo de la escala general. La tabla de ejecución permanecerá.

![Velas del índice y dos medias móviles](../../../images/shell-index-scale-00.png)

## Contenido recomendado

[Optimización](optimization.md)

[Tiempo real](real_time.md)
