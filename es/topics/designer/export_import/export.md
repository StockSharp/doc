# Exportar

Designer permite exportar cualquier tipo de dato: estrategias, bloques e indicadores. Hay varias formas de exportar:

- En el panel **Esquemas**, haga clic con el botón derecho en la estrategia, bloque o indicador. En el menú que aparece, seleccione **Exportar**.
- En la pestaña **Común**, pulse el botón **Exportar**:

![Designer Exportar estrategias 00](../../../images/designer-export-strategies-00.png)

Después de pulsar **Exportar**, según el tipo de contenido, aparecerá una ventana:

- para un [esquema](../strategies/using_visual_designer.md):

  ![Designer Exportar estrategias 01](../../../images/designer-export-strategies-01.png)

  - esquema - exportar el esquema tal cual. El modo **Independiente** es necesario para esquemas que usan sus propios elementos o indicadores. En este caso, todos los elementos internos se exportarán dentro del diagrama de la estrategia.
  - código - convertir el esquema en código C#.
  - DLL - compilar el diagrama en una DLL. El código compilado se guardará en el archivo.

- para [código](../strategies/using_code.md):

  ![Designer Exportar estrategias 02](../../../images/designer-export-strategies-02.png)

  - esquema - exportar el código como archivo JSON, que incluirá tanto el propio código como las referencias necesarias para compilarlo.
  - código - exportar el código tal cual.
  - DLL - compilar el código en una DLL. El código compilado se guardará en el archivo.

- para una [dll](../strategies/using_dll.md), aparecerá una ventana de selección de archivo.

## Cómo mover un diagrama a un perfil limpio

Si el bloque no está disponible en otro ordenador, seleccione **Diagrama** y active **Independiente**. Sin esta casilla de verificación, el diagrama puede hacer referencia a un elemento que existe únicamente en el perfil original. Es conveniente comprobar el archivo a través de [importación](import.md) en un perfil separado. El árbol debería mostrar tanto la estrategia como el elemento personalizado. Para el ensayo histórico, seleccione separadamente el instrumento y el almacenamiento de la historia.

Al pasar a Shell, verifique los parámetros tras volver a abrir. Compruebe que las primeras ejecuciones coincidan en tiempo, dirección, precio y volumen. Un ejemplo de esta verificación se proporciona en la sección [diagrama de Designer en Shell](../../shell/run_strategies_from_designer.md).

## ¿Cómo verificar el resultado de la exportación?

Guarde tres versiones de una configuración. **Diagrama** es necesario para la edición posterior de los bloques, **Código** — para trabajar con el texto del programa, **DLL** — para cargar un tipo previamente compilado. Revise el diagrama con elementos personalizados utilizando la casilla de verificación **Independiente** en un perfil separado.

Compare el diagrama original con el código compilado y la biblioteca cargada. La prueba utilizó el histórico de `BTCUSDT@BNBFT` desde el 1 de marzo hasta el inicio del 4 de marzo de 2024. Con idénticos ajustes del emulador y sin comisiones se obtuvieron 19 ejecuciones, una posición final de +1 y un resultado de 375,70. Compare también el sentido, precio y volumen de cada ejecución. Si cambia el incremento mínimo de precio, la comisión o las reglas de ejecución, repita la prueba de referencia.

![Exportación del esquema como código fuente](../../../images/designer-scheme-export.png)

## Véase también

[Ejecución de estrategias fuera de Designer](../live_execution/running_strategies_outside_of_designer.md)
