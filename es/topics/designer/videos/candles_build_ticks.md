# Compresión de velas desde ticks

Elija un instrumento del mercado de datos que tenga ticks conservados. Especifique el intervalo de minutos y configure **Construir desde → Ticks**. Repita la búsqueda. Verifique el precio de apertura contra la primera operación, el precio de cierre contra la última operación, los máximos y mínimos contra todos los precios en el intervalo. El volumen es la suma de los volúmenes de todas las operaciones.

Construya una vela de cinco minutos y compare su volumen con la suma de los volúmenes de las cinco velas de un minuto del mismo intervalo. Compare solo intervalos completos. Si falta la última vela en el extremo derecho, compruebe la [condición de cierre](../strategies/using_visual_designer/elements/data_sources/candles.md).

![Vela creada a partir de operaciones del intervalo seleccionado](../../../images/designer-candles-from-ticks.png)

> [!Video https://www.youtube.com/embed/hSvD3JBuUGE]
