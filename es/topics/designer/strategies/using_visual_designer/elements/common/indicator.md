# Indicador

![Designer indicador 00](../../../../../../images/designer-indicator-00.png)

Este bloque se usa para calcular valores de indicadores.

## Conectores de entrada

- **Cualquier dato** – tipo específico de datos con base en el cual debe calcularse el indicador seleccionado (según el indicador, puede ser un valor numérico, una vela, etc.).

## Conectores de salida

- **Indicador** – valor calculado del indicador, que puede usarse para mostrarlo en el panel de gráfico o para cálculos posteriores.

## Parámetros

- **Tipo de indicador** - parámetro usado para seleccionar el indicador deseado, y varios parámetros adicionales que corresponden al tipo de indicador seleccionado. El conjunto de estos parámetros cambia cuando cambia el tipo de indicador seleccionado.
- **Final** - pasar solo [valores finales](../../../../../api/indicators.md) del indicador.
- **Formada** - pasar solo valores cuando el indicador está completamente [formado](../../../../../api/indicators.md).

![Designer indicador 01](../../../../../../images/designer-indicator-01.png)

## ¿Cuándo comienza un indicador a producir valores?

Conecte la misma serie de velas cerradas a dos SMA de períodos 3 y 7. Active **Formado** en ambos indicadores. Cree dos líneas en el gráfico y conecte cada una por separado. La primera SMA está lista en la tercera vela y la segunda en la séptima. Compare la media de los tres precios de cierre con el valor de la primera línea. Al cambiar el campo a **Precio más alto**, el cálculo usa los máximos.

![Dos medias móviles de distintos periodos en la leyenda](../../../../../../images/designer-sma-warmup.png)

## Véase también

[Lista de indicadores](../../../../../api/indicators/list_of_indicators.md)
[Condición lógica](logical_condition.md)
