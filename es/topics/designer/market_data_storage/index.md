# Índice

Abra **Datos del mercado** y cree un índice. Antes de hacerlo, guarde las tarjetas para ambos instrumentos. Por ejemplo, establezca el código `RATIO@BNB`, paso de precio 0,0001, y la expresión `BTCUSDT@BNB / ETHUSDT@BNB`. Verifique la fórmula, guarde la expresión y luego abra nuevamente la tarjeta.

Compare los precios de cierre de dos velas provenientes del mismo intervalo. Divida la primera por la segunda y redondee el resultado a cuatro decimales. Para un par de velas de tutorial que comienzan el 21 de diciembre de 2025 a las 00:05 UTC, el resultado es 29,6723. Los picos de las velas individuales pueden ocurrir en momentos diferentes, por lo que su ratio no produce el valor máximo del índice.

Véase también [Cálculo del Índice en Diagrama](../strategies/using_visual_designer/elements/data_sources/index.md) y [Índice en Hydra](../../hydra/instruments_and_boards/index.md).

![Comprobación de la fórmula de la relación entre dos precios](../../../images/designer-index-expression.png)
