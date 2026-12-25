# Descargar datos de mercado

Para obtener los datos históricos del instrumento, seleccione el instrumento requerido en la lista **Todos los instrumentos** y muévalo a la lista de instrumentos **Activos**. Defina el período de datos históricos, seleccione el tipo y el marco temporal para las velas y haga clic en el botón **Iniciar**. Todos los datos se guardarán en el [Almacenamiento de datos de mercado](../market_data_storage.md).

Cuando termine la descarga, junto al botón **Inicio** aparecerá su resultado: **Hecho**, **Operación cancelada** o **Fallido** con la causa del error.

![Designer Inicio rápido 02](../../../images/designer-quick-start-02.png)

## Cargar un día de datos desde Hydra

En Hydra, seleccione la fuente **Historia de Binance**, el instrumento `BTCUSDT@BNB` y velas de cinco minutos. Para un día, establezca la fecha en 21 de diciembre de 2025 en ambos límites de la tarea. Desactive la continuidad en tiempo real. Especifique una carpeta separada, formato binario, y espere a que finalice la carga.

En Designer, abra **Datos del mercado**. Seleccione la misma raíz, formato y centro de negociación. En la fecha requerida, verifique la marca en la columna **m5**. Antes de comparar con el registro, convierta las horas a una sola zona horaria.

![Instrumento y tipo de datos en una tarea de Hydra](../../../images/designer-hydra-history.png)
