# Comparação

![Captura de ecrã de Comparação](../../../../../../images/designer-comparison-00.png)

Um elemento é usado para comparar dois objetos de entrada.

## Conectores de entrada

- **Valor 1** - valores que podem ser comparados (por exemplo, um valor numérico, uma cadeia de texto, um valor de indicador, etc.).
- **Valor 2** - valores que podem ser comparados (por exemplo, um valor numérico, uma cadeia de texto, um valor de indicador, etc.).

## Conectores de saída

- **Sinalizador** - o valor do sinalizador (indica o estado e tem dois valores: ativado (true) e desativado (false)).

## Parâmetros

- **Esquerda** - o parâmetro cujo valor será usado no lado esquerdo da comparação.
- **Operador** - a condição pela qual os valores passados devem ser comparados.
- **Direita** - o parâmetro cujo valor será usado no lado direito da comparação.

Quando altera o operador, o nome do cubo muda automaticamente para o nome do operador.

## Estado e transição

Para verificar se a primeira média móvel está acima da segunda, selecione `>`. O resultado pode permanecer verdadeiro por várias velas. [Cruzamento](crossing.md) detecta uma mudança na ordem relativa entre elas. Defina pontos de interrupção nos dois saídas e compare quantas vezes cada um dispara. Um evento ausente e um valor falso têm significados diferentes.

## Conteúdo recomendado

[Indicador](indicator.md)
