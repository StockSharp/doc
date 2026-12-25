# Almacenamiento de datos de mercado

Terminal utiliza el almacenamiento de datos de mercado para instrumentos, velas, operaciones tick y libros de órdenes. La guía compartida de Designer explica cómo seleccionar instrumentos y consultar o descargar su historial.

Consulte

[Almacenamiento de datos de mercado](../designer/market_data_storage.md)

## Verificar otro directorio o formato

Corrija el par de configuraciones originales, disco y formato de almacenamiento. Seleccione un instrumento de un mercado, un día y un tipo de datos. Para las velas, verifique adicionalmente el intervalo.

Mantenga la misma unidad de almacenamiento y cambie solo el formato de los datos. Restablezca el formato original y cambie solo la unidad. Una tabla vacía puede indicar que en la ubicación elegida no hay registros de ese tipo. Cambiar de formato no traslada los datos.

Comparezca el rango general de dos series temporales mediante el precio de apertura, el precio de cierre y el volumen. En el ejemplo de control, las velas de 60 minutos coincidieron, aunque el resto del día solo estaba presente en el primer catálogo. Restablezca las configuraciones originales y verifique los límites del período.
