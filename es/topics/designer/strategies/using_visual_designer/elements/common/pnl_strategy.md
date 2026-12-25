# Estrategia P&L

![Captura de Estrategia P&L](../../../../../../images/designer-strategypnldiagramelement-00.png)

El elemento proporciona información de P\/L de la estrategia.

## Conectores de salida

- **P\/L no realizado** – valor numérico del beneficio\/pérdida no realizado.
- **P\/L realizado** – valor numérico del beneficio\/pérdida realizado.
- **Comisión** – valor numérico de la comisión.

## ¿Cómo verificar tres resultados?

Coloque puntos en las salidas de la parte realizada, la parte no realizada y la comisión. Cuando una posición está abierta, compárese el cambio de valor con el precio del instrumento. Después de su cierre completo, la parte no realizada se reinicia a cero.

Para comprobar el resultado neto, sume la parte realizada y la no realizada y reste la comisión una sola vez. En el ejemplo, −0,76 + 0 − 0,20 da −0,96. Compare el resultado con las [estadísticas](../../../../user_interface/components/statistics.md) en el mismo instante.

![Beneficio realizado, beneficio latente y comisión en el esquema](../../../../../../images/designer-pnl-components.png)

## Contenido recomendado

[Valor anterior](prev_value.md)
