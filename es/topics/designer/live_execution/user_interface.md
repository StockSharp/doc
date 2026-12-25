# Interfaz

Abra la copia de la estrategia en la carpeta **En vivo**. En la pestaña **En vivo** de la cinta, seleccione la **Cartera** y el **Instrumento**. Pulse **Inicio** para ejecutar la estrategia y **Detener** para terminar la ejecución.

![Copia de negociación en Designer](../../../images/designer-interface-live-trade-00.png)

La pestaña de la estrategia muestra el gráfico, las órdenes, las operaciones, las posiciones y las estadísticas. Abra paneles adicionales desde el grupo de componentes. Consulte las [propiedades de negociación en vivo](../user_interface/components/live_settings.md).

Al añadir una estrategia a **En vivo**, Designer copia el [esquema](../strategies/using_visual_designer.md) o el [código](../strategies/using_code.md) original. Edite el original en la carpeta **Backtest**. Si inicia la copia de negociación después de modificar el original, Designer le pregunta si quiere actualizarla.

![Confirmación para actualizar la copia de negociación](../../../images/designer-interface-live-trade-01.png)

- **Sí** aplica los cambios del original e inicia la copia actualizada.
- **No** inicia la copia de negociación guardada.
- **Cancelar** deja la estrategia detenida.

## Conecte y inicie una instancia de estrategia

Revise el estado de conexión por separado del estado de la estrategia en el [Panel de Estrategias](strategies_dashboard.md). Después de seleccionar el portafolio y el instrumento, ejecute solo la línea requerida. Asegúrese de que el gráfico correspondiente al documento actual se actualice. Para detener, seleccione la misma línea y espere a que finalice. El programa puede permanecer conectado después de detener la instancia de la estrategia.

## Véase también

[Configuración de la conexión](../connections_settings.md)
