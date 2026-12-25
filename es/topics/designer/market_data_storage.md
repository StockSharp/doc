# Almacenamiento de datos de mercado

La misma estrategia puede asignarse a [diferentes almacenes de datos](market_data_storage/getting_started.md). Antes de comparar los resultados, asegúrese de que las raíces de los carpetas sean diferentes, y que la fecha y el tipo de datos requeridos estén marcados en ambos calendarios. Para cargar datos desde Hydra, comience con [un día completo](market_data_storage/download_market_data.md).

El almacenamiento de datos históricos está diseñado para cargar datos de mercado (instrumentos, velas, operaciones tick y libros de órdenes) desde distintas fuentes y guardarlos en un almacenamiento local o remoto. [Designer](../designer.md) puede usar fuentes tanto de datos históricos como de datos en tiempo real ([Conectores](../api/connectors.md)). Después, la información almacenada queda disponible para su uso por estrategias de negociación.

Para abrir la pestaña **Datos de mercado**, cambie a la pestaña **Común** y haga clic en el botón **Datos de mercado**. El área **Datos de mercado** está dividida en tres zonas. La zona izquierda contiene la lista de todos los instrumentos recibidos de todas las fuentes que se han conectado alguna vez. Las zonas centrales contienen los instrumentos activos. Con estos instrumentos puede descargar o ver el historial descargado. La zona derecha muestra los datos disponibles para el instrumento seleccionado en la zona central, y también puede descargar datos usando el instrumento seleccionado.

![Designer Repositorio de datos históricos 00](../../images/designer-repository-of-historical-data-00.png)

Seleccione el instrumento en **Activos**. A la derecha, elija el almacén de datos históricos o [cree uno](market_data_storage/getting_started.md). El panel muestra los datos disponibles para ese instrumento.

## ¿Cómo elegir un día para probar?

Abra el panel de datos de mercado. Seleccione la unidad de almacenamiento, el formato de los datos, el instrumento y su mercado. Busque la serie en el calendario y compruebe la fecha en esa fila. Puede haber velas diarias sin velas de un minuto para ese mismo día.

Vaya a las configuraciones de ensayo histórico y especifique el período de forma separada. El calendario muestra la disponibilidad de los datos, mientras que los límites de cálculo los establece la estrategia. Al volver a ejecutar, asegúrese de que el intervalo en el **Velas** coincida con la serie verificada o que se seleccione una fuente disponible para su construcción.

## Contenido recomendado

[Primeros pasos](market_data_storage/getting_started.md)
