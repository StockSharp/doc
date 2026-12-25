# Valor anterior

![Designer Valor anterior 00](../../../../../../images/designer-previous-value-00.png)

El cubo se usa para obtener el valor anterior pasado a la entrada, con el desplazamiento especificado.

## Conectores de entrada

- **Cualquier dato** - cierto tipo de dato recibido y pasado.

## Conectores de salida

- **Cualquier dato** - cierto tipo de dato recibido y pasado, introducido en la entrada con el desplazamiento especificado en los parámetros.

## Parámetros

- **Tipo de datos** - tipo de dato que puede introducirse a través del conector de entrada. Si cambia este parámetro, el tipo de dato de los parámetros se cambia automáticamente.
- **Desplazamiento** - tamaño del desplazamiento; indica cuántos cambios se retrasará el valor de salida respecto al de entrada.

## Desplazarse una vela

Establezca el tipo en **Velas** y un desplazamiento de 1. Después de la primera vela completada, devuelva nada. En la segunda vela, compárese el tiempo de salida con el tiempo de salida de la primera vela. En la tercera vela, compárese el tiempo de salida con el tiempo de salida de la segunda vela. Si se requiere una señal solo después de varios eventos, use [retardo](delay_value.md).

![Serie de velas conectada a los bloques de valor anterior y retardo](../../../../../../images/designer-previous-candle.png)

## Contenido recomendado

[Aleatorio](random.md)
