# Ejecutar una estrategia en Binance Futures Demo

El esquema `Sample candles` muestra velas de cinco minutos de BTCUSDT de Binance Futures Demo. Permite comprobar la conexión, el inicio de la estrategia, el gráfico y la detención.

1. En la [configuración de la conexión](../connections_settings.md), añada [Binance](../../api/connectors/crypto_exchanges/binance.md). Active el modo demo, seleccione la sección Futures, introduzca la clave API y el secreto de la cuenta demo y conéctese.
2. En la carpeta **Backtest**, haga clic con el botón derecho en `Sample candles` y seleccione **En vivo**. Designer abre la copia de negociación en una pestaña nueva.

   ![Comando En vivo en el menú contextual de la estrategia de ejemplo](../../../images/designer-example-of-live-trading-00.png)

3. En la pestaña **En vivo** de la cinta, seleccione la cuenta demo en **Cartera** y BTCUSDT en **Instrumento**.

   ![Cinta En vivo con BTCUSDT y el botón Inicio](../../../images/designer-example-of-live-trading-01.png)

4. Pulse **Inicio** y abra **Gráfico**. Designer carga desde la plataforma las velas de cinco minutos de BTCUSDT.

   ![Velas de cinco minutos de BTCUSDT en el gráfico de la estrategia](../../../images/designer-example-of-live-trading-02.png)

5. Gire la rueda del ratón sobre el gráfico para ampliar un tramo del historial.

   ![Detalle ampliado del gráfico de la estrategia en ejecución](../../../images/designer-example-of-live-trading-03.png)

6. Pulse **Detener**. Cuando se detenga la estrategia, **Inicio** volverá a estar disponible.

   ![Estrategia de ejemplo detenida](../../../images/designer-example-of-live-trading-04.png)

## Verifique el flujo de datos después de un reinicio

El demo utiliza `BTCUSDT@BNBFT`. Espere a que se actualice la vela de cinco minutos actual. Para una verificación adicional, mantenga el gráfico abierto y reinicie la estrategia desde el [panel de estrategias](strategies_dashboard.md). Los valores y la marca de tiempo de la vela muestran cuándo se reanuda el flujo. El diagrama no debe enviar órdenes ni modificar la posición. Cuando termine, detenga la estrategia y luego desconéctese.

## Véase también

[Interfaz de negociación en vivo](user_interface.md)
