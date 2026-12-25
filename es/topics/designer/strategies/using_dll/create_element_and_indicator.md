# Crear un cubo e indicador

El algoritmo para crear un cubo o indicador desde un ensamblado DLL es similar al proceso desde código (vea la creación de un [cubo](../using_code/csharp/creating_your_own_cube.md) e [indicador](../using_code/csharp/create_own_indicator.md)), excepto por la etapa de selección de contenido. De forma similar, al añadir una [estrategia desde DLL](../using_dll.md), puede elegir tanto el tipo de cubo como el tipo de indicador si están creados en la DLL conectada:

![Crear un cubo e indicador 00 (1)](../../../../images/designer-import-element-00.png)

Para el ejemplo de indicador, agregue el ensamblado `StockSharp.Algo.Indicators.dll`. La clase base para los indicadores es [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator).

![Crear un cubo e indicador 00 (2)](../../../../images/designer-import-indicator-00.png)

Al crear un cubo, incluya el paquete NuGet [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) para compilar el código. Contiene la clase base para todos los cubos: [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement).

Al añadir cubos o indicadores conectados al diagrama, debe seguir los pasos descritos en las secciones de [cubo](../using_code/csharp/creating_your_own_cube.md) o [indicador](../using_code/csharp/create_own_indicator.md).

## Una ensamblada con dos tipos

La biblioteca de ejemplos `ChartTools.dll` contiene el elemento personalizado `CandleSplit` y el indicador `CloseSpan`. Al agregar un **Elemento personalizado**, seleccione el primer tipo. Al agregar un **Indicador**, especifique la misma DLL y seleccione el segundo tipo. La lista muestra los tipos adecuados para el elemento que está agregando.

En el panel, busque un elemento por el nombre de una configuración guardada, por ejemplo `ChartTools`. En el **Indicador** bloque, encuentre la propiedad `CloseSpan` bajo **Tipo**. Aplicar la misma vela a ambos escenarios. En el tutorial, el cuerpo de la tercera vela es igual a 0,02. Cuando el umbral es 0,2, se activa el rama para valores pequeños. Cuando el umbral es 0,02, se activa la rama para valores grandes. El rango de tres precios de cierre es de 0,10 en ambos casos.

![Umbral del bloque personalizado de la biblioteca en el esquema](../../../../images/designer-library-block.png)

## Véase también

[Depuración de un cubo DLL con Visual Studio](debug_dll_in_visual_studio.md)
