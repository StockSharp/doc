# Combinación

![Captura de Combinación](../../../../../../images/designer-association-00.png)

El cubo se usa para combinar datos del mismo tipo procedentes de distintos cubos en un único parámetro de salida para pasarlos a otro elemento, o para dividir los datos recibidos en varios elementos.

## Conectores de entrada

- **Cualquier dato** - especifica el tipo de datos recibidos y pasados.

## Conectores de salida

- **Cualquier dato** - especifica el tipo de datos recibidos y pasados.

## Parámetros

- **Tipo** - especifica el tipo de datos recibidos y pasados.

## ¿Cuándo se necesitan entradas diferentes?

Para el flujo general, establezca el tipo **Valor del indicador** y conecte ambas medias a una sola entrada. Cada valor recibido generará un evento separado. Si es necesario comparar dos líneas, pase ellas a entradas separadas [Comparación](comparison.md). Si es necesario alinear los valores por tiempo, utilice [Sincronización](sync.md).

## Contenido recomendado

[Comparación](comparison.md)
