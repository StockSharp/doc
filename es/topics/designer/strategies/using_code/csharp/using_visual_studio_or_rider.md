# Trabajar en un editor externo

Puede desarrollar una estrategia en Visual Studio, Rider o Visual Studio Code. Elija el método de propagación de cambios al Diseñador.

- **Archivo original.** Seleccione **Común → Importar → Estrategia** y abra el archivo `.cs`. El Diseñador guardará una copia propia. El compilado del proyecto externo no actualizará automáticamente dicho archivo.
- **Construir.** [Importar la DLL](../../using_dll.md) y seleccionar el tipo requerido. Para reconstruir, detenga el cálculo, actualice el archivo en la misma ruta y verifique sus parámetros en el [panel de DLL](../../using_dll/dll_panel.md).

## Compare dos versiones

En la primera versión, establezca el libro de órdenes de origen en `Book A`. Cambie la línea en el editor externo a `Book B` y reconstruya el proyecto. En la fuente ya importada, el primer nombre permanecerá. Importe la fuente modificada por separado y renombre la nueva tarjeta. Al alternar entre ellas, verifique el nombre de la fuente y los precios idénticos en una sola instantánea.

Verifique la versión de .NET objetivo y las referencias del proyecto contra las ensambladas instaladas. Si ocurre un error de compilación `CS0012`, revise el nombre de la dependencia faltante en el mensaje del compilador. En este ejemplo, el proyecto requiere una referencia a `StockSharp.Reporting.dll`.

![Dos nombres para la fuente del libro de órdenes en el editor externo](../../../../../images/designer-external-editor.png)
