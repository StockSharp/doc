# Indicadores

Terminal utiliza el catálogo de indicadores de StockSharp para el análisis técnico. El catálogo enlaza cada indicador y explica qué calcula.

Consulte [Lista de indicadores](../api/indicators/list_of_indicators.md)

## Superponer el indicador sobre el precio o utilizar una zona separada

Para una media móvil, seleccione la zona de la vela en [el gráfico](user_interface/components/chart.md) y agregue un indicador a través de **ƒx**. Especifique la serie en la que se calculará la línea. Para el RSI, agregue una zona de precio debajo del precio y llame al indicador específicamente dentro de esa zona. Verifique que el RSI ahora tenga su propia escala.

Al tratar con múltiples series, verifique el instrumento, el intervalo y la fuente. Una línea basada en velas de cinco minutos con un ajuste de 20 períodos y una línea con el mismo período basada en velas de quince minutos cubre duraciones históricas diferentes.
