# Valor anterior

![Designer Valor anterior 00](../../../../../../images/designer-previous-value-00.png)

O cubo é usado para obter o valor anterior passado para a entrada, com o deslocamento especificado.

## Conectores de entrada

- **Quaisquer dados** - um determinado tipo de dados recebido e passado.

## Conectores de saída

- **Quaisquer dados** - um determinado tipo de dados recebido e passado, introduzido na entrada com o deslocamento especificado nos parâmetros.

## Parâmetros

- **Tipo de dados** - o tipo de dados que pode ser introduzido através do conector de entrada. Se alterar este parâmetro, o tipo de dados dos parâmetros é automaticamente alterado.
- **Desvio** - o tamanho do deslocamento, isto é, por quantas alterações o valor de saída ficará atrasado em relação ao de entrada.

## Deslocar de uma vela

Defina o tipo como **Velas** e um deslocamento de 1. Após a primeira vela completada, retorne nada. Na segunda vela, compare o horário de saída com o horário de saída da primeira vela. Na terceira vela, compare o horário de saída com o horário de saída da segunda vela. Se for necessário um sinal apenas após vários eventos, use [atraso](delay_value.md).

![Série de velas ligada aos blocos de valor anterior e atraso do sinal](../../../../../../images/designer-previous-candle.png)

## Conteúdo recomendado

[Valor aleatório](random.md)
