# Mapeo de símbolos

El mismo instrumento puede llamarse de forma diferente en distintos sistemas de negociación, y sus datos y órdenes pueden pasar por distintas conexiones. Para ello, [Designer](../../designer.md) tiene tres ventanas.

## Mapeo de códigos

El botón **Mapeo de códigos** del panel de datos de mercado abre la ventana **Códigos de instrumentos <\-> Códigos de adaptadores**. En la lista situada sobre la tabla se selecciona la conexión, el botón ![Designer botón Añadir 00](../../../images/designer-creation-tool-00.png) añade una línea y el botón de eliminar quita la seleccionada. En las columnas **Código del instrumento** y **Código del mercado** se indica el instrumento tal como se llama en **Designer**, y en las columnas **Código en el adaptador** y **Código de mercado en el adaptador**, tal como lo llama la conexión seleccionada.

## Instrumentos y conexiones

La opción **Instrumentos y conexiones** de la lista desplegable del botón **Conectar** de la pestaña **Común** abre una ventana en la que, para un instrumento y un tipo de datos, se elige la conexión a través de la cual se reciben esos datos. El botón **Añadir** añade una línea en la que se rellenan las columnas **Instrumento**, **Tipo de datos** y **Conexión**; el botón **Eliminar** quita la línea seleccionada.

![Designer asignación de instrumentos 01](../../../images/designer-security-mapping-01.png)

## Carteras y conexiones

La opción **Carteras y conexiones** de la misma lista abre una ventana igual para las carteras: en la columna **Cartera** se indica la cartera y en la columna **Conexión**, la conexión a través de la cual se envían sus órdenes.

En [Terminal](../../terminal.md) ambas ventanas se abren desde el menú **Configuraciones** del [menú principal](../../terminal/user_interface/ribbon.md).

## Usear un símbolo local para dos proveedores de datos

Establezca un código local, por ejemplo `BTCLOCAL@BNB`, y mapee separadamente dicho código al código de cada fuente. Incluya la asignación requerida. Para la verificación, seleccione un día y un intervalo de vela. Cargue los datos de cada proveedor en su propio almacén de datos.

Verifique que ambas series coincidan con un mismo código local. Para un día completo de datos continuos de cinco minutos, se esperan 288 horarios de apertura desde las 00:00 hasta las 23:55 UTC. El número de entradas coincidentes no demuestra alineación de precios. Compare las velas por hora. La ruta de envío de órdenes se establece de forma independiente.

![Correspondencia del código local BTCLOCAL con BTCUSDT en Binance](../../../images/designer-instrument-mapping.png)
