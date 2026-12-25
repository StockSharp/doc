# Gestión de riesgos

Abra una estrategia y seleccione **Riesgos** en la pestaña [**Backtest**](components/backtesting_settings.md) o [**En vivo**](components/live_settings.md). Detenga la estrategia antes de editar sus reglas. **OK** guarda las reglas con la configuración. **Cancelar** descarta los cambios.

En la ventana Riesgos, es necesario seleccionar una **Regla de riesgo**, configurar la condición de activación para la **Regla de riesgo** y la acción (cerrar posiciones, detener negociación, cancelar órdenes) que se ejecutará cuando ocurra la condición de la **Regla de riesgo**.

Puede configurar varias reglas del mismo tipo con distintas acciones. Para cada mensaje que comprueba, la estrategia ejecuta la acción de la primera regla aplicable de la lista guardada. En el ejemplo de abajo, un volumen de orden de al menos 20 activa la primera regla, que cancela órdenes.

![Designer Regla de riesgo](../../../images/designer-risk-rule.png)

### Lista de reglas de riesgo

Lista de reglas de riesgo

- **P/L** - regla de riesgo que monitorea el tamaño del beneficio/pérdida.
- **Posición** - regla de riesgo que monitorea el tamaño de la posición.
- **Posición (tiempo)** - regla de riesgo que monitorea la vida útil de una posición.
- **Comisión** - regla de riesgo que monitorea el tamaño de la comisión.
- **Deslizamiento** - regla de riesgo que monitorea el importe del slippage.
- **Precio de orden** - regla de riesgo que monitorea el precio de una orden.
- **Volumen de orden** - regla de riesgo que monitorea el volumen de una orden.
- **Orden (frecuencia)** - regla de riesgo que monitorea la frecuencia de colocación de órdenes.
- **Error al registrar/cancelar la orden** - regla de riesgo que monitorea el número de errores durante el registro/cancelación de órdenes.
- **Precio de operación** - regla de riesgo que monitorea el precio de una operación.
- **Operación (volumen)** - regla de riesgo que monitorea el volumen de una operación.
- **Operación (frecuencia)** - regla de riesgo que monitorea la frecuencia de realización de operaciones.
- **Error** - regla de riesgo que monitorea el número de cualquier error.

## Probar el límite de riesgo

En **Ensayo histórico → Riesgos**, agregue una regla **Volumen de la orden** con acción **Detener la negociación**. Para una orden de 3 unidades, realice tres pruebas independientes con umbral de 4, 3 y 2. Reemplace la misma regla.

En el primer caso, la orden se ejecuta. En los otros dos casos, se activa el mecanismo de protección. La igualdad al umbral ya es suficiente. Verifique el valor en la advertencia contra el volumen de la orden, luego abra **Operaciones** y verifique que efectivamente se produjera la ejecución.

![Regla de riesgo por volumen de la orden](../../../images/designer-volume-risk.png)
