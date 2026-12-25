# Elementos compuestos

## ¿Qué entradas, salidas y propiedades ve el autor de la estrategia?

Abra **Común → Añadir → Elementos propios → Diagrama**. Cree dos ramas para comparar los valores actuales con los de la vela anterior. Para cada bloque interno, decida independientemente lo que se debe exportar externamente.

1. En **Configuraciones avanzadas → Común**, habilite **Sockets** para las fuentes de las dos líneas y para el final **Y**. Aparecen conector externos de salida de estos elementos. El entrada dinámica puede tener un conector adicional de reserva.
2. En la comparación entre **Ahora** y **Antes**, habilite **Parámetros** para que los operadores puedan ser modificados en la estrategia. Desactive la bandera para los valores anteriores de elementos auxiliares.
3. Guarde el elemento y agréguelo a la estrategia desde la paleta. Verifique los nombres de los conectores externos y las propiedades de cada instancia.

![Puertos y parámetros visibles del bloque compuesto](../../../../images/designer-composite-ports.png)

Al componer esquemas, a menudo hay conjuntos de elementos que forman una funcionalidad completa y pueden usarse en distintos esquemas o muchas veces dentro de un mismo esquema con distintos valores de propiedades. Estos conjuntos de elementos pueden colocarse en un elemento compuesto separado, que luego se usará como cualquier cubo normal.

Un elemento compuesto es un esquema normal que se guarda\/carga\/edita igual que cualquier esquema de estrategia.

La casilla **Puertos** determina los puertos visibles desde fuera y **Parámetros** controla las propiedades disponibles en la instancia. Revise las dos opciones en cada elemento interno.

Consideraremos el uso de elementos compuestos con el ejemplo de la estrategia de cruce de medias móviles, que ilustra el uso del elemento compuesto [Cruce](elements/common/crossing.md) varias veces. La estrategia puede abrir una posición larga cuando la media móvil corta cruza la larga de abajo hacia arriba, y una posición corta cuando la media móvil corta cruza la larga de arriba hacia abajo. El esquema de la parte de la estrategia de cruce de medias móviles donde se determina el momento del cruce se muestra en la siguiente figura:

![Designer Creación de elementos compuestos 00](../../../../images/designer-creating-composite-elements-00.png)

Como el cruce de medias móviles difiere solo por su posible dirección (la corta cruza de arriba abajo o de abajo arriba), la parte del esquema que determina el momento del cruce puede extraerse a un elemento compuesto separado. Al añadir este elemento al esquema, se especifican las propiedades que definen el algoritmo de cruce de medias móviles. El esquema del elemento compuesto por el que se determina el cruce se muestra en la siguiente figura:

![Designer cruce 01](../../../../images/designer-crossing-01.png)

El diagrama del elemento compuesto consta de elementos simples y se basa en memorizar los valores actuales (Prev In 1 y Prev In 2) y comparar entre sí los pares de valores actuales (CurrComparison) y anteriores (PrevComparison). Como cada uno de los valores de entrada se usa en dos elementos del diagrama, los elementos [Combinación](elements/common/combination.md) (In 1, In 2) se colocan en la entrada del elemento compuesto; permiten dividir una entrada en dos elementos y pasar el valor de entrada a los elementos [Comparación](elements/common/comparison.md) y [Valor anterior](elements/common/prev_value.md). Cuando llega un nuevo valor a la entrada, se comparan los valores actuales y se pasa un nuevo valor al elemento [Valor anterior](elements/common/prev_value.md), desde el cual se pasa el valor anterior para la entrada actual; luego se comparan los valores anteriores. Si se cumplen ambas condiciones, lo que se comprueba mediante la condición And [Condición lógica](elements/common/logical_condition.md), entonces el valor de la bandera activada se pasa a la salida del elemento compuesto, que puede usarse como disparador para una acción posterior.

Para los cubos CurrComparison y PrevComparison, se establece la bandera **Parámetros** del grupo de propiedades **Común**. Por lo tanto, las propiedades de estos cubos se incorporan a las propiedades del elemento compuesto [Cruce](elements/common/crossing.md), que se especificarán posteriormente al usar un elemento compuesto en el esquema de la estrategia.

![Designer cruce 00](../../../../images/designer-crossing-00.png)

## Actualizar un plantilla y conservar las configuraciones en el diagrama

Agregue dos instancias. Para la primera, cambie **Ahora** de `>=` a `>`. Compruebe el elemento original y la segunda instancia. Luego establezca **Ahora** en `>` y **Antes** en `<=` en el modelo. Agregue una tercera instancia desde el panel para ver sus valores iniciales.

Las instancias existentes pueden almacenar sus configuraciones. Verifique los operadores para cada una, elimine el bloque de prueba y [exporte el diagrama con dependencias](../../export_import/export.md). Importar en un perfil separado mostrará si un solo archivo es suficiente para la transferencia.

![Comparar dos valores en velas consecutivas](../../../../images/designer-composite-instance.png)

## Contenido recomendado

[Mostrar velas en el gráfico](schema_samples/display_candles_on_chart.md)
