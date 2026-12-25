# Tempo de trabalho

![Designer tempo de trabalho 00](../../../../../../images/designer-working-time-00.png)

Este bloco é utilizado para determinar o tempo de trabalho da estratégia. Por exemplo, para definir quando ocorre negociação para um instrumento específico ou quando a estratégia tem permissão para negociar.
#### Conectores de entrada

- **Quaisquer dados** - o bloco aceita qualquer valor, mas usa a respectiva marca temporal, que depois é comparada com os parâmetros do bloco.
#### Conectores de saída

- **Sinalizador** - um sinalizador que determina se a marca temporal cumpre os parâmetros do bloco (true) ou não (false).
#### Parâmetros

- **Hora inicial** - a hora de início do tempo de trabalho.
- **Hora final** - a hora de fim do tempo de trabalho.

O bloco pode ser utilizado para determinar quando a negociação é realizada para vários instrumentos de diferentes plataformas de negociação.

![Designer tempo de trabalho 01](../../../../../../images/designer-working-time-01.png)

## Limites de agenda

Para verificar, defina **De** para 07:05 e **Até** para 07:10 UTC. Compare os eventos no início, no final e após o intervalo. Ambas as fronteiras são inclusivas. Durante a pausa, quando nenhum dado de entrada chega, também não há nova resposta lógica. Verifique isso colocando um ponto de interrupção no código [horário](current_time.md).

## Ver também

[A negociação é permitida](trade_allow.md)
