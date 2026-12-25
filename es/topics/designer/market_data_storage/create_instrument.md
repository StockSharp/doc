# Crear instrumento

Al hacer clic en el botón **Crear instrumento** ![Designer botón Añadir 00](../../../images/designer-creation-tool-00.png), se abre la ventana **Edición**. Para crear un instrumento, debe rellenar sus propiedades y hacer clic en el botón **Aceptar**:

![Designer botón Añadir 01](../../../images/designer-creation-tool-01.png)

Los instrumentos de distintas fuentes tienen identificadores unificados. Esto se hace para que el código del robot de negociación no dependa del tipo de conexión ([Conectores](../../api/connectors.md)). Para el identificador del instrumento se usa la siguiente sintaxis: **\[código del instrumento\]@\[código del mercado\]**. Por ejemplo, para las acciones de Apple en la bolsa NASDAQ el identificador será **AAPL@NASDAQ**.

Antes de crear una tarjeta, abra el directorio de historial y verifique el identificador completo. Por ejemplo, para las acciones de Sber, se requiere el código `SBER` y el mismo mercado que figura en el archivo local. El mismo código corto en mercados diferentes da lugar a instrumentos distintos. Una vez guardado, localice la entrada en la ventana de selección de instrumentos de la estrategia. Verifique el código y el mercado en columnas separadas.

## Contenido recomendado

[Editar instrumento](edit_instrument.md)
