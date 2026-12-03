# Asociación de instrumentos y conexiones

El mismo instrumento puede llamarse de forma diferente en distintos sistemas de negociación. Es posible asociar el instrumento con las conexiones a través de las cuales se negociará y especificar cómo se identifica en el sistema de negociación externo.

Esto permite organizar los datos recibidos y simplificar el almacenamiento. En la práctica, todos los datos entrantes de distintas fuentes se consolidarán en un solo lugar, no por el nombre de la fuente, sino por el nombre del instrumento.

Esto también es útil al negociar el mismo instrumento en distintos mercados o a través de distintas conexiones (o brókeres). Además, permite obtener datos desde una conexión y realizar operaciones a través de otra.

Para asociar instrumentos y conexiones, siga estos pasos:

1. Abra **Instrumentos** en la barra de herramientas. En el panel de instrumentos, pulse **Asignaciones**.

   ![Asignaciones en el panel de instrumentos](../../../images/hydra-security-mappings-open.png)

2. Seleccione el adaptador en la lista, por ejemplo **ByBit**.

   ![Selección de adaptador para la asignación de instrumentos](../../../images/hydra-security-mappings-selector.png)

3. Pulse **+**. Escriba el identificador de StockSharp en **Código del instrumento** y **Código del mercado**. En **Código en el adaptador** y **Código de mercado en el adaptador**, indique el identificador para la conexión seleccionada. El ejemplo asigna `BTC-USD@CRYPTO` al instrumento `BTCUSDT@BBITLIN` de ByBit.
4. Pulse **Guardar**. Repita el procedimiento para cada conexión que precise una asignación.

   ![Asignación de instrumento para ByBit](../../../images/hydra-security-mappings-example.png)

Para las asignaciones del **Servidor Hydra**, abra **Datos del mercado** → **Instrumentos y conexiones**.

![Asignaciones de instrumentos para el Servidor Hydra](../../../images/designer-security-mapping-01-00.png)
