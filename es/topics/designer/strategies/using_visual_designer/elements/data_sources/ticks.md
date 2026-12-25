# Ticks

![Designer fuente de ticks](../../../../../../images/designer-ticks-00.png)

Este bloque se usa para recibir datos **Tick** para un instrumento.

### Conectores de entrada

- **Instrumento** – instrumento para el cual es necesario recibir ticks.

### Conectores de salida

- **Tick** – una transacción tick.

### Parámetros

- **Suscribirse por señal** – suscribirse a datos solo después de que llegue un disparador.

## Volumen máximo dentro de un minuto

Conecte el flujo de ticks a un elemento que recuerde el volumen máximo del minuto actual. Cuando cambie el minuto, reinicie el conteo desde cero. En el ejemplo del tutorial, se encuentran dos operaciones con un volumen de 105. Al seleccionar solo volúmenes estrictamente mayores, solo queda el precio de la primera operación. Si se permite la igualdad, el segundo evento reemplazará el precio. Más detalles en [ejemplo de estrategia](../../../../videos/strategy_max_volume.md).

![Precio de la operación seleccionada en la salida del bloque personalizado](../../../../../../images/designer-largest-tick.png)

## Véase también

[Índice](index.md)
