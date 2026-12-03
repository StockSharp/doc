# Envolvente

**Envolvente** es un indicador que forma un canal creado al desplazar una media móvil por un valor específico. El método de construcción del indicador replica exactamente la construcción de bandas de Bollinger, excepto por el cálculo de la distancia entre las líneas exteriores y el promedio. Si las bandas de Bollinger usan la desviación estándar para este cálculo, en **Envolvente** esta distancia se establece manualmente en la configuración.
Los parámetros establecidos son el período de la media móvil y el tamaño de la desviación.

Para utilizar el indicador, se debe utilizar la clase [Envelope](xref:StockSharp.Algo.Indicators.Envelope).

![Gráfico del indicador Envolvente](../../../../images/indicator-envelope.png)

## Véase también

[EMA](ema.md)
