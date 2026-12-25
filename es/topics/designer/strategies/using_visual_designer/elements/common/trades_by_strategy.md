# Operaciones por estrategia

![Designer Estrategia de transacción 00](../../../../../../images/designer-trades-strategy-00.png)

El cubo se usa para obtener todas las operaciones de la estrategia.

## Conectores de entrada

- **Instrumento** - instrumento para el que necesita obtener operaciones. Si el instrumento no se pasa, se transfieren a la salida las operaciones de todos los instrumentos de la estrategia.

## Conectores de salida

- **Operaciones** – operaciones que ocurren en el instrumento especificado. Pueden mostrarse utilizando el elemento **Panel de gráfico**.

## Apertura y cierre de operaciones

Muestre el flujo en el gráfico y asocie los números de órdenes con la tabla **Operaciones**. Para [protección de posiciones](../positions/protect.md), utilice la salida específicamente en la orden de apertura. Si todas las ejecuciones de la estrategia se dirigen hacia la protección, sus propias operaciones de cierre volverán al input.
