## Sincronización

![Designer sincronización 00](../../../../../../images/designer_sync_00.png)

El bloque Synchronization está diseñado para acumular y sincronizar datos de varias fuentes (por ejemplo, velas de distintos instrumentos, distintos marcos temporales, combinaciones de velas y transacciones) y posteriormente emitirlos cuando se acumula una cierta cantidad. Este bloque es útil para crear índices personalizados o arbitraje.

## Conectores de entrada

- **Entrada**: cuando se conecta una nueva fuente de datos, se crean automáticamente un conector de salida correspondiente y un nuevo conector de entrada. El número de valores entrantes es ilimitado.

## Parámetros

- **Intervalo** determina la ventana temporal a la que pertenece cada valor. Para completar un grupo, todas las entradas conectadas deben aportar un valor de la misma ventana.
- **Borrar elementos** borra los valores almacenados tras emitir un grupo completo. Con la opción desactivada se pueden reutilizar los últimos valores dentro de la misma ventana.

## Ejemplos de uso

1. Crear un índice personalizado para varias acciones, donde se deben considerar distintas series temporales de diversas fuentes de datos.
2. Arbitraje entre distintos mercados usando datos temporales sincronizados para identificar diferencias temporales de precio.

En este ejemplo, el bloque sincroniza las velas de cinco minutos de `ETHUSDT@BNBFT` y `BTCUSDT@BNBFT`. Los convertidores extraen luego los precios de cierre y `a / b` envía al gráfico la relación entre ETH y BTC. Si falta una vela en un intervalo, no se genera un punto para ese intervalo.

![Designer sincronización 01](../../../../../../images/designer_sync_01.png)
