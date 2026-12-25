# Sincronización

![Designer sincronización 00](../../../../../../images/designer-sync-00.png)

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

![Designer sincronización 01](../../../../../../images/designer-sync-01.png)

## ¿Cómo esperar por ambas series?

Conecte las velas de cinco minutos al primer entrada, las velas de minutos al segundo entrada. Establezca el intervalo de sincronización en un minuto y active la eliminación de la lista. Utilice las salidas con los números correspondientes.

Después del primer minuto, el precio solo se conoce durante un intervalo breve. Espere a que finalice la vela de cinco minutos. En el ejemplo, ambas velas emitidas tienen un tiempo de apertura de 10:00. El valor para cinco minutos se conoce posteriormente que el primer minuto.

**Tiempo de espera** limita el periodo de espera para un conjunto incompleto tras la expiración de la ventana. Cero deja el periodo de espera sin restricción. El tiempo de espera se verifica basándose en la hora de llegada de los datos. Si falta un lado, la ventana expirada puede ser descartada en la próxima actualización. Véase [ejemplo para cotizaciones](../../schema_samples/get_best_price_for_instrument.md).

![Velas de uno y cinco minutos antes de sincronizar](../../../../../../images/designer-sync-timeframes.png)
