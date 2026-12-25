# Pruebas en la nube

## Antes de enviar un trabajo en la nube

Ejecute un ensayo histórico breve localmente en primer lugar. Active la ejecución en la nube. La ruta local y el formato de almacenamiento ya no determinan la fuente de datos. Inicie sesión, introduzca al menos tres caracteres, como `SBER`, en el catálogo de la nube y verifique el mercado. Un instrumento en su base de datos local puede no tener datos en la nube.

Si el programa le pide que se inicie sesión o confirme el instrumento, el cálculo aún no ha sido enviado. Antes de confirmar, verifique las fechas, los parámetros y las condiciones del servicio. El estado de la tarea aceptada puede encontrarse en la pestaña **Nube**.

![Opción de simulación histórica en la nube en la cinta](../../../images/designer-cloud-toggle.png)

Para probar estrategias en la nube, primero es necesario encontrar todos los instrumentos de interés. Para ello, en **Designer** debe abrir el panel de búsqueda de instrumentos disponibles para pruebas en la pestaña **Nube**:

![Pruebas en la nube 01](../../../images/designer-backtest-cloud-01.png)

Al introducir el nombre del instrumento en el campo de búsqueda y hacer clic en **Buscar** (o pulsar **Intro**), el servidor de StockSharp devuelve los resultados de búsqueda adecuados. A la derecha de los nombres de los instrumentos también se indicarán los rangos de fechas de los datos históricos.

Este procedimiento debe realizarse solo una vez para cada instrumento nuevo. Después, los instrumentos encontrados se guardarán localmente en el disco y, al reiniciar **Designer**, ya se cargarán desde el almacenamiento local. Este paso es necesario porque se requiere especificar el instrumento al iniciar la estrategia (así como al especificar instrumentos directamente en el bloque [Variable](../strategies/using_visual_designer/elements/data_sources/variable.md)).

Después de esto, debe volver a la estrategia y habilitar la opción de nube en la pestaña **Prueba histórica**:

![Pruebas en la nube 00](../../../images/designer-backtest-cloud-00.png)

Al iniciar la prueba, la estrategia se enviará a la nube de StockSharp en lugar de probarse localmente:

![Pruebas en la nube 02](../../../images/designer-backtest-cloud-02.png)

Una vez completada la prueba, el informe con los resultados se mostrará en la pestaña de tareas en espera:

![Pruebas en la nube 03](../../../images/designer-backtest-cloud-03.png)

Si desea ver el historial de pruebas en la nube, así como las tareas activas actuales, abra el panel **Tareas** en la pestaña **Nube**:

![Pruebas en la nube 04](../../../images/designer-backtest-cloud-04.png)
