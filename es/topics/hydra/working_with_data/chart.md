# Gráfico

Abra **Datos del mercado → Gráfico**. Seleccione el instrumento y las fechas de inicio y fin. En la barra vertical de la izquierda, elija un intervalo para el que ya tenga velas almacenadas. Pulse **Buscar**. Si quiere interrumpir la carga, pulse **Detener**.

![Velas de cinco minutos de BTCUSDT en Binance el 18 de diciembre de 2026](../../../images/hydra-chart-pane-00.png)

## Precio y volumen

Arrastre hacia abajo el tirador central del separador para dar más espacio al precio. La casilla junto al nombre de la serie en la leyenda permite mostrarla u ocultarla sin cambiar la altura del panel.

![Los paneles de precio y volumen comparten el eje temporal tras el ajuste](../../../images/hydra-intraday-chart-volume.png)

Para comparar una vela con la [tabla](view_and_export/candles.md), seleccione allí el mismo instrumento, fecha e intervalo. Sitúe el puntero sobre la vela y busque la fila con la misma hora de apertura. Compare los precios de apertura, máximo, mínimo y cierre, además del volumen.

## Añadir el ADX

1. Pulse **ƒx** en la barra izquierda y elija **Añadir panel**. Debajo del volumen aparecerá un panel con su propia escala.
2. Haga clic con el botón derecho dentro del panel nuevo y seleccione **Indicador…**.
3. Busque **ADX**, seleccione el resultado y deje **Período** en 14. Si solo hay una serie, mantenga marcada la casilla **Selección automática de velas**. Si hay varias, desmárquela y elija las velas al pulsar **OK**.

![ADX con período 14 y selección automática de velas](../../../images/hydra-chart-adx-picker.png)

Hydra calcula el [ADX](../../api/indicators/list_of_indicators/adx.md) a partir de las velas seleccionadas. En el panel inferior verá tres líneas. El ADX mide la fuerza de la tendencia y las líneas DI+ y DI− permiten comparar el movimiento alcista con el bajista. Arrastre hacia arriba el separador situado sobre el indicador para ver las líneas con más detalle.

![Velas de BTCUSDT, volumen y líneas ADX, DI+ y DI− en un mismo eje temporal](../../../images/hydra-chart-adx.png)

Para [calcular y exportar los valores](view_and_export/indicators.md), abra la tabla de indicadores. Las herramientas de dibujo se describen en [Gráfico del Terminal](../../terminal/user_interface/components/chart.md).

## Véase también

[Generación de velas](candles_generation.md)

[Ver datos de mercado](view_and_export.md)
