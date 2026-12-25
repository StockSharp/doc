# Velas

Hydra puede generar velas a partir de operaciones descargadas y exportar los resultados. La guía de generación de velas explica cómo elegir el tipo de vela y sus parámetros.

Consulte la sección [Generación de velas](../candles_generation.md).

## Cómo leer un día guardado

Abra **Datos de mercado → Velas**. Seleccione `BTCUSDT@BNB` y un día con datos ya guardados. Elija un intervalo de 5 minutos y **Construir desde → No construir**. Pulse **Buscar**. Si mantiene el intervalo de 1 minuto y en el disco solo hay velas de cinco minutos, aparecerá **Sin datos**.

![Apertura, precios, volumen y estado de las velas de cinco minutos](../../../../images/hydra-five-minute-bars.png)

Para la negociación sin interrupciones, un día desde 00:00 hasta 23:55 UTC contiene 288 intervalos de cinco minutos. En el tiempo de Moscú, esto corresponde a 03:00 hasta 02:55 del día siguiente. El cambio de fecha al final de la tabla se debe a la zona horaria.

## Verifique un intervalo de quince minutos

Tome tres velas completas que comiencen a las 03:00, 03:05 y 03:10. Utilice el primer precio de apertura y el último cierre. Tenga en cuenta el máximo alto y el mínimo bajo, luego sume todos los volúmenes. Compare estos cinco valores con la vela de quince minutos a las 03:00. Todos los 96 intervalos coincidieron en el día de muestra.
