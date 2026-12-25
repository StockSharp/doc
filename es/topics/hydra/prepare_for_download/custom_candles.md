# Velas personalizadas

El usuario puede seleccionar un **tipo personalizado** de velas y elegir de forma independiente qué velas se construirán; las velas se construirán "sobre la marcha", es decir, inmediatamente.

![Hydra tipo de vela 00 00](../../../images/hydra-type-candle-00-00.png)

Consideremos un ejemplo de esta construcción. La bolsa **ByBit** no proporciona la posibilidad de recibir velas con un marco temporal de 10 minutos.

![Hydra tipo de vela 00 01](../../../images/hydra-type-candle-00-01.png)

Secuencia para obtener dichas velas:

1. Seleccione velas **personalizadas**.
2. En la configuración, especifique velas **TF** y un período de 10 minutos.
3. En el campo **Construir desde** especifique a partir de qué se construirán las velas: **Ticks** (ByBit no tiene registro de órdenes) ![Hydra tipo de vela 00 02](../../../images/hydra-type-candle-00-02.png)
4. Establezca el período. Como puede ver, junto al nombre de la vela apareció la indicación **Generadas**.![Hydra tipo de vela 00 03](../../../images/hydra-type-candle-00-03.png)
5. Haga clic en Iniciar y los datos empezarán a descargarse.![Hydra tipo de vela 00 04](../../../images/hydra-type-candle-00-04.png)
6. Vaya a la sección de velas y [vea los datos descargados](../working_with_data/view_and_export.md).![Hydra tipo de vela 00 06](../../../images/hydra-type-candle-00-06.png)

Como puede ver, los datos se han recibido correctamente.

Consideremos un ejemplo en el que necesitamos obtener un [RangeCandleMessage](xref:StockSharp.Messages.RangeCandleMessage):

1. Seleccione velas **personalizadas**.
2. En la configuración, especifique velas **Rango** y el valor 10.
3. En el campo **Construir desde** especifique a partir de qué se construirán las velas: **Ticks**.![Hydra tipo de vela 00 07](../../../images/hydra-type-candle-00-07.png)
4. Establezca el período.
5. Haga clic en Iniciar y los datos empezarán a descargarse.![Hydra tipo de vela 00 08](../../../images/hydra-type-candle-00-08.png)
6. Vaya a la sección de velas y [vea los datos descargados](../working_with_data/view_and_export.md).![Hydra tipo de vela 00 09](../../../images/hydra-type-candle-00-09.png)

## Establezca un intervalo de siete minutos

Elige velas por periodo de tiempo. Establece días, horas y segundos en cero, luego introduce 7 en el campo de minutos. Si ves un solo campo y el tipo de vela de tick está seleccionado, el valor cuenta las operaciones. Verifica el tipo antes de guardar. Elige los datos de entrada y verifica la cobertura para las fechas que necesitas. Una fuente que proporcione velas de 1 minuto y 5 minutos puede no tener una serie de 7 minutos.
