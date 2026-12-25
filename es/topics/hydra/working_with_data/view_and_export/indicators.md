# Indicadores

En el panel que aparece, seleccione el instrumento, el rango de tiempo de interés, especifique el tipo de datos a partir del cual se construirá el indicador, establezca el [indicador](../../../api/indicators/list_of_indicators.md) y sus parámetros, y luego haga clic en el botón ![Hydra botón Buscar](../../../../images/hydra-find.png):

![Hydra exportar indicador](../../../../images/hydra-export-indicator.png)

Para ver el gráfico de valores, simplemente haga clic en el botón ![Hydra velas](../../../../images/hydra-candles.png).

![Hydra exportar vista de indicador](../../../../images/hydra-export-indicator-view.png)

Los valores recibidos se pueden [exportar al formato requerido](../export_data.md).

## Verificación de cálculo

Para la SMA con un periodo de 3, sume los tres primeros precios de cierre y divídalo entre 3. Para el segundo valor completo, excluya el primer precio de cierre y añada el cuarto. Alinee los puntos por el tiempo de la vela. Cuando se cambie de cinco minutos a quince minutos, el mismo periodo de 3 ahora cubre 45 minutos en lugar de 15.

![Ajustes de SMA y valores por hora](../../../../images/hydra-indicator-values.png)
