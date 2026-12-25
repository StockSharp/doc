# Precios de ejercicio

![Captura de Precios de ejercicio](../../../../../../images/designer-derivatives-00.png)

El cubo se usa para obtener una lista de opciones por un filtro especificado.

### Conectores de entrada

- **Instrumento** – instrumento, el activo subyacente.

### Conectores de salida

- **Opciones** - lista de opciones por activo subyacente.

### Parámetros

- **Tipo de opción** – el tipo de opción puede ser opción de compra (call) u opción de venta (put).
- **Fecha de vencimiento** - fecha de vencimiento de la opción.
- **Strike (←)** — número de pasos por debajo del strike central. Un campo vacío deja este lado sin restricción.
- **Strike (→)** — número de pasos por encima del strike central. En un paso de 500, un desplazamiento de tres pasos corresponde a 1 500 puntos.

## Elija dos opciones con el mismo strike

Especifique el activo subyacente, la fecha de vencimiento y el tipo **Call** o **Opción de venta**. Los desplazamientos hacia la izquierda y hacia la derecha se definen por el número de pasos a lo largo de los precios de ejercicio disponibles. Para verificar, establezca ambos límites en cero, luego compárelos con el rango que consiste en un paso hacia la izquierda y dos pasos hacia la derecha.

En el conjunto de ejemplo `RIM5@FORTS` con fecha de vencimiento 19 de junio de 2025 y sin selección por tipo, la estrategia central 110 000 produce dos contratos. Si solo llega un contrato, verifique el tipo y la presencia de ambas entradas en la lista de referencia.

![Tipo de opción, vencimiento e intervalo de precios de ejercicio](../../../../../../images/designer-strike-filter.png)

## Contenido recomendado

[Cruce](../common/crossing.md)
