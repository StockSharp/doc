# Uso de DLL

## Cómo instalar y actualizar el ensamblado

En **Común → Importar → Estrategia**, seleccione **DLL**. Especifique el archivo y el tipo específico de estrategia desde la lista. Verifique la ruta y la hora de modificación. Añada las bibliotecas requeridas de versiones compatibles. Cargue únicamente ensamblados cuyo origen conozca.

Detenga la prueba y sustituya la DLL en la misma ruta. En el ejemplo `DepthLab`, el nombre de la fuente cambia de `Book A` a `Book B` al recompilar. Compare los resultados con la misma instantánea del libro de órdenes antes y después de reiniciar Designer. Para conservar una copia editable, guarde también el diagrama o el código fuente al [exportar](../export_import/export.md).

![Ruta, versión y tipo seleccionado en la biblioteca de estrategias](../../../images/designer-dll-metadata.png)

El uso de DLL listas resulta familiar para quienes desean trabajar continuamente en entornos **Visual Studio** y **JetBrains Rider**. Este enfoque ofrece varias ventajas frente a escribir [código](using_code.md) dentro de **Designer**:

- Editor de código mejorado en comparación con el editor integrado dentro de **Designer**.
- Al recompilar el código, el contenido dentro de **Designer** se actualiza automáticamente.
- Posibilidad de dividir el código en varios archivos (en el enfoque de [código](using_code.md), solo es posible la variante OneFile-OneStrategy).
- Uso del [depurador](using_dll/debug_dll_in_visual_studio.md).

### Crear un proyecto en Visual Studio

1. Para crear una estrategia en **Visual Studio**, debe crear un proyecto:

![Designer Creación de un cubo DLL en Visual Studio 00](../../../images/designer-creating-dll-element-in-visual-studio-00.png)

2. A continuación, debe escribir el código de la estrategia. Para un inicio rápido, puede copiar el código de SmaStrategy, que se crea como plantilla en [estrategia desde código](using_code/csharp/first_strategy.md):

![Designer Creación de un cubo DLL en Visual Studio 03](../../../images/designer-creating-dll-element-in-visual-studio-03.png)

3. Para compilar el código, incluya el paquete NuGet [StockSharp.Algo](https://www.nuget.org/packages/stocksharp.algo), que contiene la clase base para todas las estrategias: [Strategy](xref:StockSharp.Algo.Strategies.Strategy).

![Designer Creación de un cubo DLL en Visual Studio 04](../../../images/designer-creating-dll-element-in-visual-studio-04.png)

Si la estrategia usa interfaces de gráficos, incluya el paquete NuGet [StockSharp.Charting.Interfaces](https://www.nuget.org/packages/stockSharp.charting.interfaces). Estas interfaces no contienen la lógica real de gráficos y solo son necesarias para compilar el código. Cuando la estrategia se ejecuta en **Designer**, el renderizado real de gráficos ocurre mediante estas interfaces.

4. Después de crear la estrategia, el proyecto debe compilarse pulsando **Compilar solución** en la pestaña **Compilar**.

![Designer Creación de un cubo DLL en Visual Studio 01](../../../images/designer-creating-dll-element-in-visual-studio-01.png)

5. En Visual Studio, de forma predeterminada, el proyecto se compila en la carpeta …\\bin\\Debug\\net10.0.

![Designer Creación de un cubo DLL en Visual Studio 02](../../../images/designer-creating-dll-element-in-visual-studio-02.png)

### Añadir DLL a Designer

1. Añadir una estrategia desde una DLL es similar a crear una estrategia desde [código](using_code.md). Pero en la etapa de definición del tipo de contenido debe elegir **DLL**:

![Designer creación de estrategia DLL 00](../../../images/designer-creation-strategy-dll-00.png)

2. En la ventana debe especificar la ruta al ensamblado (debe ser compatible con .NET 10) y elegir el tipo. Esto último es necesario porque una DLL puede contener varias estrategias (o [cubos con indicadores](using_dll/create_element_and_indicator.md)). Después de hacer clic en **Aceptar**, la estrategia se añadirá al panel **Esquema** y estará lista para usarse:

![Designer creación de estrategia DLL 01](../../../images/designer-creation-strategy-dll-01.png)

3. La ejecución de la estrategia en [prueba histórica](../backtesting/user_interface.md), en [modo en vivo](../live_execution/getting_started.md) y otras operaciones funcionan de forma similar a una estrategia creada desde diagramas y código:

![Designer creación de estrategia DLL 02](../../../images/designer-creation-strategy-dll-02.png)
