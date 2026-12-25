# Mapeo de instrumentos

Consulte la sección [Asociación de instrumentos y conexiones](../instruments_and_boards/matching_instruments_connections.md).

## Envíe al cliente un código de mercado diferente

En el panel **Instrumentos y conexiones**, seleccione **Hydra como servidor**. Las dos primeras columnas definen el código y el mercado para el cliente. Las dos columnas de la derecha especifican el instrumento y el mercado en el adaptador. Aunque el código del instrumento sea el mismo, complete ambas parejas de campos.

![Correspondencia de BTCUSDT@DEMO del cliente con BTCUSDT@BNB del adaptador](../../../images/hydra-server-symbol-map.png)

Preservar la correspondencia. A partir de la solicitud del cliente, los datos de referencia, luego los datos de un día conocido por código `BTCUSDT@DEMO`. Comparar las velas con la serie original `BTCUSDT@BNB`. Para control, solicitar un instrumento no añadido a la tabla. Su mercado debería permanecer sin cambios.
