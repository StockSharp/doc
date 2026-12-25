# Fórmula

![Captura de ecrã de Fórmula](../../../../../../images/designer-universal-formula-00.png)

Um cubo é usado para calcular uma fórmula matemática com um número arbitrário de argumentos. Pode escolher uma fórmula da lista disponível ou escrever a sua própria. No caso de escrever a sua própria fórmula, o número de conectores de entrada é determinado automaticamente.

## Conectores de entrada

- **Valor** - o valor com o qual pode realizar operações matemáticas (por exemplo, um número ou indicador). O número de valores de entrada depende da fórmula.

## Conectores de saída

- **Resultado** - valor calculado da fórmula matemática.

## Parâmetros

- **Fórmula** - conjunto predefinido de fórmulas matemáticas.

Juntamente com os operadores matemáticos padrão, pode usar as seguintes funções:

- **abs(a)** - devolve o valor absoluto de um número.
- **acos(a)** - devolve o ângulo cujo cosseno é igual ao número especificado.
- **asin(a)** - devolve o ângulo cujo seno é igual ao número especificado.
- **atan(a)** - devolve o ângulo cuja tangente é igual ao número especificado.
- **ceiling(a)** - devolve o menor inteiro que é maior ou igual a um número especificado.
- **cos(a)** - devolve o cosseno do ângulo especificado.
- **exp(a)** - devolve o valor de **e** elevado à potência especificada.
- **floor(a)** - devolve o maior inteiro que é menor ou igual ao número especificado.
- **log(a)** - devolve o logaritmo natural (com base **e**) do número especificado.
- **log10(a)** - devolve o logaritmo de base 10 do número especificado.
- **max(a, b)** - devolve o maior de dois números decimais.
- **min(a, b)** - devolve o menor de dois números decimais.
- **pow(a, b)** - devolve o número especificado elevado à potência especificada.
- **sign(a)** - devolve um inteiro que indica o sinal do número especificado.
- **sin(a)** - devolve o seno do ângulo especificado.
- **sqrt(a)** - devolve a raiz quadrada do número especificado.
- **tan(a)** - devolve a tangente do ângulo especificado.
- **truncate(a)** - calcula a parte inteira do número especificado.

## Alcance de vela e excedência de limiar

Leia `HighPrice` e `LowPrice` da mesma vela. Conecte o alto ao entrada `a` e o baixo ao `b`. Verifique três resultados diferentes.

| O que aprender | Expressão |
|---|---|
| Tamanho do intervalo | `a - b` |
| O limite foi ultrapassado? | `a - b > 2` |
| Quantidade excedente sob a mesma seleção | `a - b - 2` |

Ao alterar o limite para 1,50, escreva `1.5` nas expressões. Atualize tanto a condição quanto o cálculo do excedente. Uma comparação estrita retorna falso para uma vela exatamente no limite.

![Máxima e mínima da mesma vela na fórmula](../../../../../../images/designer-range-formula.png)

## Conteúdo recomendado

[Indicador](indicator.md)
