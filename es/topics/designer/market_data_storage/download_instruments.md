# Descargar instrumentos

Al hacer clic en el botón **Descargar instrumentos** ![Descargar instrumentos](../../../images/designer-download-instruments-button.png), se abre la ventana **Descargar instrumentos**. Para descargar un instrumento, introduzca el código del instrumento o seleccione la bandera **Todos**, elija la fuente de datos y haga clic en **Aceptar**. [Designer](../../designer.md) empieza a buscar instrumentos en la fuente seleccionada. Todos los instrumentos encontrados se añaden a la lista de instrumentos en el panel **Todos los instrumentos**. Si se selecciona el almacenamiento como fuente y ya contiene instrumentos descargados, [Designer](../../designer.md) encontrará todos los instrumentos disponibles en ese almacenamiento. Esto puede ser útil cuando el historial de un instrumento ya se ha descargado y copiado a la carpeta del almacenamiento. De forma predeterminada, [Designer](../../designer.md) usa su propio almacenamiento, por lo que si guardó datos en otra carpeta, preste atención a la ruta del almacenamiento y al formato de datos (bin o csv).

![Designer Descargar las herramientas 00](../../../images/designer-download-instruments-00.png)

Al hacer clic en el botón **Añadir conexión**, se abre la ventana [Configuración de conexiones](../connections_settings.md).

## Verifique que los detalles del instrumento hayan sido guardados

En **Datos del mercado**, seleccione la conexión y establezca el código del instrumento, por ejemplo `BTCUSDT`. Verifique el diagrama y el centro de negociación. Para un par de spot en el ejemplo, se utiliza `BTCUSDT@BNB`. Guarde el instrumento encontrado y registre el paso de precio, paso y volumen mínimo.

Desconecte la fuente de datos, reinicie la aplicación desactivando la conexión automática y busque el ID completo del instrumento en la lista local. Una segunda búsqueda puede no devolver nuevos elementos si el instrumento ya está en la lista.

![Instrumentos encontrados mediante la conexión](../../../images/designer-lookup-result.png)

## Véase también

[Crear instrumento](create_instrument.md)
