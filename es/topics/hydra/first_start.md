# Primer inicio

Al iniciarse por primera vez, Hydra propone elegir las fuentes de datos. Más adelante, esta misma ventana se abre con el botón **Fuentes** de la barra de herramientas o desde el menú **Archivo**.

![Fuentes • ByBit](../../images/hydra-source-add.png)

Marque las fuentes necesarias: se puede hacer clic tanto en la casilla como en el nombre. Los filtros de la izquierda reducen la lista: mercado electrónico, tipo de datos, coste; el campo **Buscar** busca por nombre. Como ejemplo, marquemos **ByBit** y pulsemos **Agregar seleccionados**.

A continuación se abrirá una ventana igual con las utilidades, tareas que no descargan datos, sino que trabajan con los ya descargados: importación y exportación programadas, conversión, copia de seguridad en la nube. Más información sobre ellas en la sección [Utilidades](tasks.md). Si de momento no necesita utilidades, pulse **Cancelar**.

![Captura de Primer inicio 1](../../images/hydra-tasks.png)

Para cada fuente añadida, Hydra preguntará si desea habilitarla ahora. Una fuente habilitada descarga datos cuando se pulsa el botón **Inicio**; una deshabilitada se omite. Responda **Sí**.

La fuente aparecerá en el panel **Tareas** de la izquierda y en el centro se abrirá su panel: la tabla de instrumentos; debajo, la configuración de los datos que se reciben, y a la derecha, la configuración de conexión.

![ByBit • Instrumentos, Conexión](../../images/hydra-quick-start-01.png)

## Instrumentos

> [!TIP]
> Los datos se descargan solo para los instrumentos añadidos a la fuente.

Justo después de añadirla, la fuente solo tiene el instrumento auxiliar **ALL@ALL**, «todos los instrumentos de la fuente». Con él se descargan los datos que la fuente puede entregar a la vez para todos sus instrumentos. Como ejemplo, añadamos el par al contado BTCUSDT.

1. Pulse el botón **Agregar instrumentos** ![Hydra botón Añadir](../../images/hydra-add.png) encima de la tabla de instrumentos. Se abrirá la ventana de selección: a la izquierda, los instrumentos que conoce Hydra; a la derecha, los seleccionados para la fuente.

   ![Seleccionar instrumentos](../../images/hydra-securities.png)

2. Si el instrumento no aparece en la lista de la izquierda, pulse **Descargar**. Desmarque **Todo** y escriba **BTCUSDT** en **Código** para solicitar solo los instrumentos que coincidan.

   ![Descargar instrumentos • Código BTCUSDT](../../images/hydra-securities-choose-all.png)

   Para algunas fuentes, en lugar de la lista completa se pueden [indicar](prepare_for_download/instruments_list.md) los instrumentos necesarios.

3. Pulse **OK**. Al terminar la búsqueda, Hydra indica cuántos instrumentos ha añadido. El contador muestra la cantidad visible con los filtros actuales y el total. El filtro de ByBit permite ver solo los instrumentos obtenidos por esta tarea.

   ![ByBit • Instrumentos](../../images/hydra-security-full-list.png)

4. Escriba **BTCUSDT** en **Búsqueda**. El par al contado y un contrato de futuros pueden tener el mismo código. Para este ejemplo, seleccione **BTCUSDT** en el mercado **BBIT**, de tipo criptomoneda.

   ![Búsqueda • BTCUSDT / BBIT](../../images/hydra-security-full-list-00.png)

5. Pase el instrumento a la derecha con un doble clic o con el botón de la flecha y pulse **OK**.

   ![Seleccionado • BTCUSDT / BBIT](../../images/hydra-security-full-list-01.png)

## Tipos de datos y período

En la lista de tipos de datos, pulse **Ticks** y **m5**. Obtendrá tanto las operaciones individuales del par como las velas de cinco minutos.

![Seleccionar tipos de datos • Ticks, m5](../../images/hydra-type-market-data-choose.png)

Para descargar un período fijo, rellene **De** y **Hasta**. Deje **Hasta** en blanco para seguir recibiendo datos después de descargar el historial. Tanto la fuente como la licencia deben admitir datos en tiempo real. Si falla la comprobación de la licencia, Hydra restablece la fecha final.

Después de **OK**, el instrumento aparecerá en la tabla de la fuente. La tabla es jerárquica: en la fila del instrumento está su código y, debajo, los tipos de datos seleccionados con las fechas de inicio y fin.

![BTCUSDT@BBIT • Ticks, m5](../../images/hydra-choose-market-data.png)

Si para un instrumento no se ha seleccionado ningún tipo de datos o no tiene definidos el paso de precio, el paso de volumen o el número de decimales, a la izquierda de su fila aparece el icono ⚠. La descripción emergente del icono explica qué falta.

Seleccione la fila del tipo de datos y modifique sus ajustes bajo la tabla. Puede aplicar los cambios a varias filas a la vez.

- **Tipos de datos**: qué datos recibir. El conjunto depende de la fuente.

  ![Tipos de datos • Velas m5](../../images/hydra-quick-start-02-00.png)

- Abra la lista de velas junto a los botones de tipos de datos. Elija uno o varios intervalos. Use **Personalizado** para [definir sus propias velas](prepare_for_download/custom_candles.md).

  ![Marcos temporales de velas • m5](../../images/hydra-quick-start-02.png)

- Ajuste **De** y **Hasta**. Por ejemplo, seleccione solo **m5** para cambiar las fechas de las velas sin modificar las de los ticks.

  Pulse **Configuraciones** debajo de la tabla. Puede descargar velas ya formadas, generarlas a partir de otros datos o generar solo las que faltan. Para generarlas, elija los datos de origen y el campo de precio.

  ![Velas • De, Hasta, Configuraciones](../../images/hydra-quick-start-02-01.png)

## Descarga

Para comprobar la descarga, elija un día completo. En el ejemplo, ambas fechas de **m5** son el 18 de diciembre de 2026 y los ticks están desactivados. Pulse **Inicio** y observe el progreso en la fila **m5**. Hydra recibió de ByBit 288 velas de cinco minutos de BTCUSDT para ese día. En la barra de estado, **C** indica las velas recibidas y **T** los ticks.

![ByBit • BTCUSDT, m5 • 288 / 288](../../images/hydra-main-start.png)

También puede añadir [otras fuentes](data_sources/select_source.md).

Los datos descargados se pueden [ver](working_with_data/view_and_export.md), con ellos se pueden [construir velas](working_with_data/candles_generation.md) y se pueden [exportar](working_with_data/export_data.md) a distintos formatos.

## ¿Por qué el contador es mayor que el número de velas?

El interruptor de la izquierda habilita la tarea. La descarga comienza al pulsar **Inicio**. Si no recibe datos, compruebe las fechas y asegúrese de que el tipo de datos esté habilitado. El registro de la parte inferior muestra los detalles de la conexión.

![Dos pares al contado con velas de cinco minutos en la tarea de origen](../../images/hydra-source-two-pairs.png)

En un instrumento, durante un día sin interrupciones, hay 288 velas de cinco minutos. En el ejemplo con dos pares, un día de BTCUSDT ya estaba en disco. En la primera ejecución, llegaron 288 velas de ETHUSDT, seguidas por la última vela de BTCUSDT. El contador mostró 289 mensajes. En una reiniciación posterior, solo llegaron las dos velas más recientes. El contenido de ambos archivos permaneció sin cambios.

Para verificar los resultados, pare el origen y abra [velas guardadas](working_with_data/view_and_export/candles.md). Compara el número de tiempos de apertura únicos por cada instrumento.

**Ver [tutorial en video](videos/first_start.md)**.
