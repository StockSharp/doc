# Livro de IV

![Designer Volatilidade implícita no livro de ordens 00](../../../../../../images/designer-order-book-implied-volatility-00.png)

O cubo é usado para calcular um livro de ordens de volatilidade implícita.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).
- **Livro de ordens** - o livro de ordens.

### Conectores de saída

- **Livro de ordens** - os valores do livro de ordens de volatilidade implícita.

## Se parte dos níveis estiver faltando

Você precisa do livro de ofertas da opção em si, do modelo e do preço atual do ativo subjacente. Verifique que a última negociação no ativo subjacente tenha chegado, que o preço no nível selecionado seja aceitável e que a data de vencimento ainda não tenha passado. A ausência de resultado para um preço específico não implica nula volatilidade.

Compare valores antes de arredondar. Por exemplo, 28,65486% e 28,65511% diferem em menos de 0,01 ponto percentual, embora possam aparecer como 28,65 e 28,66 na tela.

![Conversão das cotações das opções em volatilidade implícita](../../../../../../images/designer-option-depth-input.png)

## Conteúdo recomendado

[Mesa de opções](option_desk.md)
