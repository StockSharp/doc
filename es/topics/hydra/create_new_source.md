# Crear nueva fuente

Para añadir su propia fuente, debe crear su propio [IMessageAdapter](xref:StockSharp.Messages.IMessageAdapter). Cómo hacerlo se describe en [Crear su propio conector](../api/connectors/creating_own_connector.md). Después de crearlo, debe añadir el archivo dll resultante a la carpeta de [Hydra](../hydra.md).

## Pruebe su fuente de datos

Para la primera verificación, basta con utilizar un adaptador que lea velas preformadas durante un día desde un archivo local. Describa el instrumento, el mercado, el paso de precio y el paso de volumen. Al buscar, devuelva instrumentos coincidentes con el identificador original de la solicitud y complete la búsqueda incluso si el resultado es vacío.

Procesar la suscripción para el intervalo seleccionado. Leer líneas por hora de apertura en UTC y respetar las fronteras de la solicitud. Para la verificación, seleccione un par y un día en la tarea.

![Fuente Demo CSV con una serie de velas y fechas límite](../../images/hydra-local-feed.png)

Detenga la tarea y compruebe el resultado en el [panel de velas](working_with_data/view_and_export/candles.md). Compare las marcas de tiempo del primer y último registro, los precios de cierre y los volúmenes con los del archivo original. Repita la comprobación con una fecha para la que el archivo no contenga datos.
