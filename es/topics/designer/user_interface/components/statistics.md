# Estadísticas

El componente **Estadísticas** es una tabla agrupada por categorías: P/L, operaciones, posiciones, órdenes. Las estadísticas ayudan a evaluar la corrección y el rendimiento de la estrategia. Por ejemplo, la estrategia de ejemplo SMA no puede tener más de 1 posición. Las estadísticas también ayudan a evaluar el rendimiento de la estrategia por otros parámetros cualitativos, como drawdown máximo, drawdown relativo, factor de recuperación, etc.

![Captura de Estadísticas](../../../../images/designer-statistics-00.png)

## ¿Por qué puede haber más ejecuciones que operaciones cerradas?

En el ejemplo con la cruzada de medias móviles, se obtuvieron diez ejecuciones. En las estadísticas, se registran tres operaciones rentables y seis operaciones perdedoras cerradas. Al final de la prueba, la posición no es cero. La última posición abierta aún no ha sido cerrada.

En este ensayo histórico, el resultado obtenido es de −0,76, la revaluación de la posición es de +0,95 y la comisión es cero. El monto total es de +0,19. Compárelo con el último punto en el [gráfico de ganancia y pérdida](pnl_equity.md). Con llenados parciales, el número de filas en la tabla de operaciones no indica el número de posiciones cerradas.

## Revise el resultado de una posición cerrada

Verifique que el volumen de compra sea igual al volumen de venta y que la posición final sea cero. Calcule el resultado basado en los precios de ejecución y reste la comisión. Compárelo con el beneficio neto. Dos ejecuciones pueden dar lugar a una misma operación cerrada.

En el ejemplo de control, vender tres acciones a un centavo más cambia el resultado de 1,39 a 1,42 mientras se mantiene la comisión sin cambios. Para verificar la caída del beneficio, compara los valores en unidades idénticas.

![Beneficio neto, comisión y caída máxima](../../../../images/designer-closed-statistics.png)

## Véase también

[Depuración](../../backtesting/debugging.md)
