# Agregue una estrategia para negociación en vivo

Para añadir una estrategia a **Negociación en vivo**, en el panel [Esquemas](../user_interface/schemas.md) haga clic con el botón derecho en la estrategia requerida de la carpeta **Backtest** y seleccione ![Designer Negociación en vivo 00](../../../images/designer-live-trade-00.png) **En vivo**. La estrategia se añadirá a la carpeta **En vivo** del panel **Esquemas**.

![Designer Negociación en vivo 01](../../../images/designer-live-trade-01.png)

También puede añadir una estrategia a la negociación en vivo haciendo clic en el botón ![Designer Negociación en vivo 00](../../../images/designer-live-trade-00.png) **En vivo** en la pestaña **Prueba histórica**.

![Designer Negociación en vivo 02](../../../images/designer-live-trade-02.png)

La carpeta **En vivo** contiene las estrategias añadidas para ejecutarse en negociación en vivo. Las estrategias en ejecución se marcan con el icono ![Designer Panel de circuitos 02](../../../images/designer-panel-circuits-02.png), y las detenidas con el icono ![Designer Panel de circuitos 03](../../../images/designer-panel-circuits-03.png).

## Cómo verificar una copia antes de comenzar

Abra una copia de negociación desde el correspondiente directorio. Asegúrese de que la estrategia original permanezca en **Prueba histórica**. Para pruebas de ejemplo, use `Sample candles` y [conexión de demostración](../connections_settings.md). El diagrama tiene una fuente de velas y salida al gráfico, pero no órdenes de negociación.

En la copia, elija un instrumento y una cartera de demostración del mismo segmento de mercado. Compruebe que en las propiedades no queden sustituciones del instrumento usadas en la prueba. Mover la copia al grupo **En vivo** no inicia la instancia.

![Creación de una copia para operar desde el menú de la estrategia probada](../../../images/designer-trading-copy.png)

## Contenido recomendado

[Interfaz de usuario](user_interface.md)
