# Modificar posición

![Designer Modificar posición 00](../../../../../../images/designer-position-modify-00.png)

El componente "Modificar posición" se usa para cambiar una posición de negociación según condiciones especificadas.

## Conectores de entrada

- **Instrumento**: instrumento para el que se modificará la posición.
- **Activador**: señal para activar la modificación de la posición.
- **Cartera**: cartera dentro de la cual ocurre la operación.
- El **volumen** es necesario para las operaciones sin condición y para abrir, aumentar o reducir una posición. Al cerrar o invertir la posición, el volumen se calcula a partir de la posición actual.
- **Último precio** y **Último volumen**: para los algoritmos "VWAP" e "Iceberg" se requieren datos sobre el último precio y volumen de la transacción.
- **Cancelar**: señal para cancelar la configuración de posición, por ejemplo, si se agota el tiempo de espera.

## Conectores de salida

- **Orden**: información sobre la orden colocada.
- **Transacción**: información sobre la transacción realizada sobre la orden.
- **Saldo**: este conector transmite información sobre la parte de la posición que no se realizó al final de la operación de modificación de posición. El valor devuelto por el conector indica el resultado de la operación:
  - `0` significa que el componente completó correctamente la operación de modificación de posición y se ejecutaron todas las acciones planificadas.
  - `-1` indica que el componente no inició la modificación de posición por una discrepancia entre la posición actual y la condición especificada (por ejemplo, si la posición actual es distinta de cero y la condición era "Abrir posición").
  - Cualquier valor mayor que `0` indica que el proceso de modificación de posición se interrumpió antes de completarse. Esto puede ocurrir por cancelación mediante la lógica del esquema o por un error durante el registro de la orden.

## Parámetros

- **Condición**: condiciones de modificación de posición:
  - **Ninguno** — una orden de volumen especificado en la dirección especificada, incluyendo cuando la posición no es cero.
  - **Apertura de posición** — entrada del volumen especificado cuando la posición es cero.
  - `Cerrar posición`: cierra la posición actual.
  - `Reducir`: reduce el tamaño de la posición actual.
  - `Aumentar`: aumenta el tamaño de la posición actual.
  - `Invertir`: Coloca una orden con el doble del volumen absoluto de la posición actual para obtener una posición de signo opuesto tras su ejecución completa.
- **Dirección**: especifica la dirección para "Abrir posición" y "Ninguna", y sirve como filtro opcional para otras condiciones.
- **Algoritmo**: las opciones incluyen "Orden de mercado", "VWAP", "Iceberg".
- **Parte**: fracción del volumen total que se dividirá en segmentos menores al usar algoritmos como "VWAP" o "Iceberg".

Si el componente recibe un disparador mientras ya ha empezado a cambiar el volumen, ignora el nuevo disparador. Si las condiciones de modificación son incompatibles con el estado actual de la posición (por ejemplo, intentar "Abrir posición" cuando ya hay una posición abierta), el componente devuelve inmediatamente `-1` a través del conector de salida **Saldo**, indicando que la operación no es necesaria y no se inició.

## Nota

Para la gestión de órdenes de bajo nivel, puede usarse el componente [Registro de orden](../orders/register.md). Para una gestión de posiciones de nivel superior, se recomienda este componente "Modificar posición".

## Verifique la posición resultante

Elija compra, ejecución al mercado y **Apertura de posición**. Conecte la señal de corte con el disparador y una variable con valor 1 al entrada de volumen. Si no conecta las entradas de instrumento y portafolio, el bloque utiliza las configuraciones de la estrategia.

Si la posición inicial es cero, busque la compra en **Operaciones**. Compruebe la salida **Saldo**. Un valor cero indica que se ha procesado todo el volumen solicitado. Una vez abierta la posición, una nueva señal con la misma condición devuelve −1. El comando no genera otra orden.

![Señal de compra conectada al bloque de posición](../../../../../../images/designer-position-fill.png)

## Véase también

- [Registro de orden](../orders/register.md)
