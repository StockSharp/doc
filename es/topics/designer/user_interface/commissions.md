# Comisiones

En el panel [Configuración de pruebas históricas](components/backtesting_settings.md), puede establecer la configuración de monitoreo de comisiones.

En la ventana **Comisiones**, debe seleccionar el tipo de comisión, establecer el valor de comisión y la condición bajo la cual se cobrará.

![Designer Regla de comisión](../../../images/designer-commission-rule.png)

### Lista de tipos de comisión

Lista de tipos de comisión

- **Órdenes (número)** – comisión por número de órdenes.
- **Orden** – comisión por la orden.
- **Orden (volumen)** – comisión por el volumen en la orden.
- **Operación (número)** – comisión por número de operaciones.
- **Operación (precio)** – comisión por el precio de la operación.
- **Operación** – comisión por la operación.
- **Operación (volumen)** – comisión por el volumen en la orden.
- **Instrumento** – comisión del instrumento.
- **Instrumento (tipo)** – comisión del tipo de instrumento.
- **Volumen de negocio** – comisión por volumen negociado.
- **Mercado** – comisión del mercado.

## Por operación o por unidad de volumen

En las configuraciones avanzadas del emulador, abra **Comisión**. Realice tres ensayos históricos con una orden de compra de volumen 3. En primer lugar, elimine las comisiones, luego seleccione **Operación**, y reemplace esta regla con **Operación (volumen)**. Establezca ambas reglas en una tasa absoluta de 2 y un mínimo de 0.

| Regla | Comisión | Resultado neto en 2,94 P/L |
|---|---:|---:|
| No | 0 | 2,94 |
| Por operación | 2 | 0,94 |
| Por unidad | 6 | -3,06 |

En este ejemplo, la posición permanece abierta. Si el resultado difiere, verifique si ambos reglas están activos simultáneamente, y compara el número de ejecuciones.

![Selección de la regla de comisiones del simulador](../../../images/designer-trade-fee.png)
