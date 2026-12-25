# Importación

[Hydra](../hydra.md) permite importar datos propios guardados en formato .csv. Para importar, abra el menú **Importar** y seleccione el tipo de datos bursátiles que desea importar.

![Captura de Importación](../../images/hydra-import-menu.png)

Se pueden importar los siguientes tipos:

- [Velas](importing/candles.md)
- [Instrumentos](importing/instruments.md)
- [Operaciones](importing/ticks.md)
- [Libros de órdenes](importing/order_books.md)
- [Registro de órdenes](importing/order_log.md)
- [Level 1](importing/level_1.md)
- [Noticias](importing/news.md)
- [Transacciones propias](importing/transactions.md)

**Ver [tutorial en video](videos/import_task.md)**

## Qué revisar antes de la importación

Abra el archivo de origen como texto. Si una línea contiene cuatro delimitadores de campo, espere cinco columnas. En el archivo de tutorial, los campos están separados por un punto y coma, y la parte fraccionaria de un número está separada por un punto. Estos son diferentes ajustes.

![Separador, omisión del encabezado y dos primeros campos del instrumento](../../images/hydra-csv-map.png)

Para un archivo con un encabezado y dos registros, salte la primera fila. Coincidir los campos en orden de archivo y haga clic en **Vista previa**. La tabla debe contener dos filas. Si hay tres filas, verifique si los encabezados han sido incluidos en la referencia. La ausencia de errores de análisis no garantiza una coincidencia correcta de campos.
