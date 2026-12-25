# Panel de Diagrama

En la pestaña **Común**, haga clic en **Esquemas**. Seleccione la carpeta, luego haga doble clic en el nombre de la estrategia o elemento. El editor se abrirá en el centro. Si varios ejemplos tienen el mismo nombre, compárelos por sus iconos y descripciones. Por ejemplo, el esquema **Sma** tiene un icono con bloques conectados.

![Descripción completa de la estrategia en una línea](../../../images/designer-single-line-description.png)

## Búsqueda y Descripción

Haga clic en el árbol y presione **Ctrl+F**. La búsqueda considera el nombre, la descripción, el identificador y el tipo. Presione **Esc** para cerrar la barra de búsqueda y ver nuevamente el árbol completo.

La columna **Descripción** se ajusta ancho según el contenido. El texto largo se mantiene en una sola línea. Si solo se ve una parte, amplíe el panel o desplace horizontalmente. Para editar la descripción, haga doble clic en la celda, introduzca texto y presione **Enter**. Los valores de los parámetros de estrategia permanecen sin cambios.

## Cómo probar una idea en copias

1. En el carpeta **Prueba histórica**, encuentre el diagrama detenido **Sma**. Haga clic derecho sobre él y elija **Copiar**.
2. Haga clic en el menú contextual en la nueva fila, elija **Renombrar**, introduzca **SMA Prueba** y presione **Enter**. Verifique el nombre en el árbol y en la pestaña del editor.

![Nueva copia de la estrategia en el árbol de simulación](../../../images/designer-strategy-copy.png)

3. En la pestaña de la copia, seleccione la media móvil superior. Cambie el periodo de 20 a 15. Abra el diagrama original y seleccione el mismo indicador. Su periodo debe seguir siendo 20.
4. Para eliminar la versión de prueba, localízala mediante la palabra **Prueba**. Compare la línea resaltada con el encabezado de pestaña y seleccione **Eliminar** del menú contextual de esta línea. Presione **Esc** y verifique que el diagrama original permanezca.

## ¿Qué se almacena en las carpetas

| Carpeta | Lo que puede hacer en ella |
| --- | --- |
| **Prueba histórica** | Cree una estrategia [a partir de bloques](../strategies/using_visual_designer.md), [escriba código](../strategies/using_code.md) o [cargue una biblioteca](../strategies/using_dll.md). |
| **Operaciones** | Abra la [copia para operar](../live_execution/getting_started.md), compruebe el instrumento y la cartera e inicie o detenga la estrategia. |
| **Elementos propios** | Assemble [bloque compuesto](../strategies/using_visual_designer/composite_elements.md). Aparecerá en el grupo correspondiente de la paleta. Se pueden utilizar múltiples instancias del bloque en un único diagrama con parámetros diferentes. |
| **Indicadores** | Escriba un [indicador en el editor](../strategies/using_code/csharp/create_own_indicator.md) o [cargue un DLL](../strategies/using_dll/create_element_and_indicator.md). Para usarlo en un diagrama, seleccione su tipo en la configuración del bloque [Indicador](../strategies/using_visual_designer/elements/common/indicator.md). |
| **Remotamente** | Abra una estrategia en el servidor, iníciela o deténgala. Puede cerrar una posición para una estrategia activamente en ejecución. |

## Cómo añadir un elemento

Haga clic con el botón derecho en el directorio deseado y elija **Añadir**. Para una estrategia, también puede elegir **Común → Añadir → Estrategia**. Las pestañas disponibles dependen del tipo de elemento. Por ejemplo, para un indicador, las pestañas incluyen código y DLL.

    ![Elección del método para crear una estrategia](../../../images/designer-panel-circuits-04.png)

Si en la pestaña **DLL** el botón **OK** no está disponible, lea el mensaje que aparece debajo de las pestañas. Verifique que la biblioteca esté cargada y contenga el tipo adecuado.

## Véase también

[Panel de registros](logs.md)
