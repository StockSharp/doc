# Registro de órdenes

El componente **Registro de órdenes** es una tabla con órdenes que muestra información completa sobre todas las órdenes de los instrumentos seleccionados.

**Registro de órdenes** tiene un filtro para seleccionar los instrumentos necesarios.

![Terminal registro de órdenes 00](../../../../images/terminal-order-log-00.png)

## Verificación del libro de órdenes

Compruebe que la conexión suministra el registro de órdenes. Siga un número de orden desde el registro hasta la cancelación, incluidos los cambios de cantidad pendiente. Si hay un identificador de operación, búsquelo en la [lista de operaciones](trades_feed.md) del mismo instrumento. Excluya la cantidad cancelada del volumen ejecutado. Solo con las operaciones no se pueden reconstruir todas las cancelaciones ni los volúmenes iniciales de las órdenes.

## Contenido recomendado

[Almacenamiento de datos de mercado](../../market_data_storage.md)
