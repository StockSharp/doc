# Variable

![Captura de Variable](../../../../../../images/designer-variable-00.png)

El cubo se usa para almacenar valores y pasar el valor previamente almacenado más adelante por la cadena de elementos.

### Conectores de entrada

- **Cualquier dato** – valor del tipo seleccionado, que se almacenará en lugar del valor predeterminado.
- **Activador** – señal (cualquier valor excepto `False`) que determina el punto en el que debe pasar el valor almacenado por el conector de salida.

### Conectores de salida

- **Cualquier dato** – valor del tipo seleccionado de datos pasados.

### Parámetros

- **Tipo de datos** - tipo de datos almacenados dentro de la variable; el tipo de los parámetros de entrada y salida depende del tipo de dato seleccionado.
- **Valor** - valor predeterminado almacenado en la variable. Este valor se usa si no se recibieron otros valores en la entrada del elemento.
- **Activar al iniciar** - cuando la casilla está seleccionada, el valor se pasará al iniciar la estrategia.

Si se selecciona el tipo de dato **Instrumento** o **Cartera**, el valor predeterminado puede faltar. En este caso, si la bandera **Parámetros** está establecida en las propiedades, al ejecutarse la estrategia estos datos se tomarán de las propiedades correspondientes de la estrategia.

## Un volumen para múltiples órdenes

Conecte la variable numérica a las entradas de volumen de ambas órdenes. Fije su valor inicial en 1 y muestre el parámetro en las propiedades de la estrategia. En otra prueba, cambie el volumen de la instancia a 3. Compruebe las operaciones y la posición final. En el ejemplo, pasó de +1 a +3 y el valor original del diagrama siguió siendo 1.

![Variable de volumen visible en los ajustes de la estrategia](../../../../../../images/designer-volume-parameter.png)

## Contenido recomendado

[Indexador](../converters/indexer.md)
