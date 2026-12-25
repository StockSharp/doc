# Lista de instrumentos

Para varias fuentes, es posible configurar la descarga de los instrumentos necesarios.

Tomemos como ejemplo la descarga de instrumentos desde la fuente **ByBit**:

1. Haga clic en **Descargar instrumentos**. De forma predeterminada está marcada la opción **Todo**: se descargarán todos los instrumentos de la fuente.![Hydra selección de instrumentos](../../../images/hydra-choose-security.png)
2. Desmarque **Todo** y marque **Condiciones adicionales**. Después se abrirá una lista de configuración avanzada para el instrumento descargado; la opción **Común** vuelve a la lista breve.![Hydra selección de instrumentos 00](../../../images/hydra-choose-security-00.png)
3. Hay que descargar los instrumentos cuyo código contiene BTC. Para ello, indique BTC en el campo **Código** y haga clic en **OK**.![Hydra selección de instrumentos 01](../../../images/hydra-choose-security-01.png)

   Después de esto, el programa [Hydra](../../hydra.md) descargará todos los instrumentos que cumplan los parámetros especificados e informará de cuántos de ellos son nuevos. ![Hydra selección de instrumentos 02](../../../images/hydra-choose-security-02.png)![Hydra selección de instrumentos 03](../../../images/hydra-choose-security-03.png)

La configuración permite al usuario seleccionar varios parámetros para el instrumento descargado.

Así, por ejemplo, el usuario puede seleccionar:

- **Paso de precio y volumen**
- **Volúmenes mínimo y máximo**
- **ID externo** ![Hydra selección de instrumentos 04](../../../images/hydra-choose-security-04.png)
- Para opciones, permite establecer el **Activo subyacente** y el **Tipo de activo** (tipo del instrumento subyacente). ![Hydra selección de instrumentos 05](../../../images/hydra-choose-security-05.png)

## Cómo seleccionar un par en el mercado deseado

En el selector de instrumentos, la tabla de la izquierda muestra los instrumentos disponibles y la tabla de la derecha contiene su selección para esta tarea. Introduzca un símbolo encima de la tabla de la izquierda para filtrar el catálogo local. La casilla **Solo** con el nombre de origen limita la lista aún más. Si no hay coincidencias, elimine la casilla y verifique el mercado.

1. Si el instrumento aún no está en la lista de referencias, haga clic en **Descargar**. Para solicitar un código específico, desmarque **Todo** y establezca una condición de búsqueda en la fuente.
2. Después de completar la búsqueda, compara **Código**, **Mercado** y **Tipo**. En el ejemplo de Binance, el código coincide entre el par spot `BTCUSDT@BNB` y el par de futuros `BTCUSDT@BNBFT`.
3. Mueva la fila requerida hacia la derecha utilizando la flecha derecha. Verifique la tabla derecha y haga clic en **OK**. Actualizar el libro de referencias no añade por sí mismo el instrumento a la tarea.

![Par BTCUSDT del mercado al contado BNB seleccionado a la derecha](../../../images/hydra-pick-one-market.png)

Después de volver a la tarea, especifique el tipo de datos y el período para la fila añadida. Cuando se seleccionan varias filas, los parámetros se aplican a todas ellas inmediatamente.

**Ver [tutorial en video](../videos/instruments_downloading.md)**
