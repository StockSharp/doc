# Horario de trabajo

![Designer tiempo de trabajo 00](../../../../../../images/designer-working-time-00.png)

Este bloque se usa para determinar el horario de trabajo de la estrategia. Por ejemplo, para definir cuándo se negocia un instrumento específico o cuándo la estrategia tiene permitido operar.
#### Conectores de entrada

- **Cualquier dato** - el bloque acepta cualquier valor, pero toma de él la marca de tiempo, que luego se compara con los parámetros del bloque.
#### Conectores de salida

- **Indicador** - bandera que determina si la marca de tiempo cumple los parámetros del bloque (true) o no (false).
#### Parámetros

- **Hora desde** - hora de inicio del horario de trabajo.
- **Hora hasta** - hora de fin del horario de trabajo.

El bloque puede usarse para determinar cuándo se realiza negociación para varios instrumentos de distintas plataformas de negociación.

![Designer tiempo de trabajo 01](../../../../../../images/designer-working-time-01.png)

## Límites de programación

Para verificar, establezca **De** en 07:05 y **Hasta** en 07:10 UTC. Compare los eventos al principio, al final y después del intervalo. Ambos límites son inclusivos. Durante la pausa, cuando no llega entrada, tampoco se genera una nueva respuesta lógica. Verifique esto colocando un punto de interrupción en la fuente [hora](current_time.md).

## Véase también

[Negociación permitida](trade_allow.md)
