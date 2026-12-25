# Posición

![Designer posición 00](../../../../../../images/designer-position-00.png)

El elemento se usa para obtener información sobre el cambio de posición para el instrumento y la cartera especificados.

### Conectores de entrada

- **Instrumento** - instrumento para el que desea obtener una posición.
- **Cartera** - cartera para la que desea obtener una posición.

### Conectores de salida

- **Posición** - valor numérico de la posición en el instrumento o el importe actual de fondos disponibles en la cuenta. Este valor se genera cuando cambia la posición o los fondos, y después de iniciar la estrategia.

### Parámetros

- **Dinero** - cuando la bandera en la entrada está establecida, el elemento solo acepta la cartera; la posición de dinero para la cartera seleccionada se pasa a la salida del elemento.

## Señal de reentrada con una posición abierta

Compare la posición actual con cero y combine el resultado con la señal de entrada usando una [condición lógica](../common/logical_condition.md) **Y**. Una vez que se haya ejecutado la compra, la segunda señal no pasará. Hasta la primera ejecución, la posición puede permanecer cero. Durante este intervalo, además, monitorea el estado de la orden activa.

![Condición Y para exigir una señal y una posición nula](../../../../../../images/designer-entry-gate.png)

## Contenido recomendado

[Proteger posición](protect.md)
