# Panel DLL

El panel DLL muestra la metainformación de un ensamblado .NET:

![Panel DLL](../../../../images/designer-panel-dll-00.png)

En el panel puede ver la hora de modificación del archivo, su versión y la ruta. La hora de modificación es la forma más sencilla de determinar qué versión del ensamblado usa **Designer**.

Al recompilar el ensamblado mediante un [programa externo](create_element_and_indicator.md), los metadatos se actualizarán automáticamente

## Cómo diferenciar dos ensamblados

El número de versión puede permanecer sin cambios durante la recompilación. Verifique la ruta completa, la hora de modificación, el tipo y los atributos desde el código fuente en sí mismo, por ejemplo, el nombre del origen del libro de órdenes. Si el proyecto original genera DLLs en una carpeta diferente, el panel seguirá monitoreando el archivo previamente seleccionado. Consulte [conexión de ensamblado](../using_dll.md).
