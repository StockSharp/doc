# Importar

Designer permite importar cualquier tipo de dato: estrategias, bloques e indicadores. Hay varias formas de importar:

- En el panel **Esquemas**, haga clic con el botón derecho en la carpeta de estrategias y, en el menú que aparece, seleccione **Importar**.
- En la pestaña **Común**, pulse el botón **Importar** y, en el menú que aparece, seleccione **Estrategia**, **Elemento propio** o **Indicador**:

![Designer Importar estrategias 00](../../../images/designer-import-strategies-00.png)

Cuando los nombres coincidan, Designer sugerirá seleccionar una acción.

![Designer Importar estrategias 01](../../../images/designer-import-strategies-01.png)

## Reimportar el mismo diagrama

Para conservar ambas opciones, seleccione **Añadir**. En el campo recién disponible, especifique un nombre diferente y confirme la importación. Utilice **Sobrescribir** cuando necesite reemplazar una opción existente.

Revise el árbol de **Esquemas**. Por ejemplo, tras reimportar un esquema independiente con un bloque personalizado, aparecieron dos estrategias y un bloque común. Ten esto en cuenta antes de editar su código fuente.

Abra ambos diagramas y verifique la conexión al input del bloque. Establezca un punto de interrupción en su salida y ejecute un ensayo histórico. Si la estrategia se carga sin generar valores, verifique el instrumento, el rango de fechas y la ruta de los datos históricos.
