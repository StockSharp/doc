# Atraso de valor

![Designer atraso 00](../../../../../../images/designer-delay-00.png)

Este componente é usado para atrasar a transmissão de um valor durante um número especificado de iterações.

## Conectores de entrada

- **Acionador** - Um sinal (qualquer valor exceto `False`) que inicializa o contador interno para iniciar a contagem decrescente do atraso.
- **Entrada** - Qualquer valor de entrada (exceto [velas inacabadas](../data_sources/candles.md) ou [valores não finais de indicadores](indicator.md)) que diminui o contador interno. Quando o contador chega a zero, é desativado e o conector de saída é ativado. Se o contador não tiver sido ativado pelo **Acionador**, os valores de entrada são ignorados.

## Conectores de saída

- **Sinal** - Emite um sinal quando o contador chega a zero, indicando o fim do atraso.

## Parâmetros

- **Duração** - Especifica a duração do atraso em iterações.

![Designer atraso 01](../../../../../../images/designer-delay-01.png)

## Como contar eventos

Na paleta, encontre **Atraso do sinal**. Defina o disparador como verdadeiro e conecte a entrada às velas completas. Para um atraso de 2, verifique a segunda vela. Para um atraso de 3, verifique a terceira vela. Após o disparador ativar, um disparador persistente verdadeiro pode iniciar um novo contador. No exemplo com um atraso de 2, o próximo stop ocorre na quarta vela. Quando o disparador é falso, os dados fluem, mas o contador não inicia.

## Ver também

- [Comparação](comparison.md)
