# Panel de estrategias

Al hacer clic en el botón **Panel** ![Designer Panel de estrategias 00](../../../images/designer-panel-strategies-00.png) de la pestaña **En vivo**, se abre el panel **En vivo**.

![Designer Panel de estrategias 01](../../../images/designer-panel-strategies-01.png)

El panel **En vivo** es una tabla que muestra todas las estrategias añadidas a **En vivo**. En el panel **En vivo** puede ver el estado actual de la estrategia y ejecutar o detener la estrategia usando los botones ![Designer Panel de circuitos 02](../../../images/designer-panel-circuits-02.png), ![Designer Panel de circuitos 03](../../../images/designer-panel-circuits-03.png).

Encima de la tabla están los botones **Iniciar todo** y **Detener todo**, que inician y detienen a la vez todas las estrategias de la tabla, y **Configuraciones** de la estrategia seleccionada: la ventana de configuración de su control remoto, la misma que abre el botón de configuración en la fila de la estrategia.

![Designer Panel de estrategias 02](../../../images/designer-panel-strategies-02.png)

- La primera columna es responsable de iniciar/detener la estrategia.
- La segunda columna es para la configuración de la estrategia.
- **En línea** indica si todos los indicadores de la estrategia están formados y todas las suscripciones han pasado al [estado](../../api/market_data/subscriptions.md) **En línea**.
- **Operaciones** permite cambiar las operaciones disponibles. Por ejemplo, prohibir abrir nuevas posiciones o aumentar las existentes.
- **Posición** muestra la posición actual para el instrumento de la estrategia. Al hacer clic en el botón de cruz se cerrará la posición.
- Las demás columnas muestran las estadísticas de negociación actuales de la estrategia.

Al hacer doble clic en una fila seleccionada, se abrirá el panel con la estrategia.

## Verificar duplicados de inicio

Conéctese al entorno de demostración y seleccione la fila `Sample candles`. Ejecute solo esta instancia. Una vez que se actualice el primer gráfico, deténgalo, espere el cambio de estado y reinícielo. Compara el tiempo de la última vela, la composición del área y el número de ejecuciones. La segunda intento debería funcionar sin necesidad de volver a abrir la pestaña.

Los comandos **Iniciar todo** y **Detener todo** se aplican a varias filas. Para comprobar una instancia individual, utilice sus acciones específicas. Una vez finalizado, verifique **Órdenes**, **Operaciones** y **Posiciones**.

![Estrategia de demostración en ejecución en el panel](../../../images/designer-demo-strategy.png)

## Contenido recomendado

[Ejemplo de ejecución en vivo](live_execution_sample.md)
