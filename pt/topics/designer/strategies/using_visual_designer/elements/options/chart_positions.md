# Gráfico de posições

![Designer opções do gráfico de posições 00](../../../../../../images/designer-graph-options-positions-00.png)

O cubo é usado para apresentar o **gráfico de posições de opções**.

Para apresentar o **gráfico de posições de opções**, é necessário adicionar o componente gráfico **gráfico de posições de opções**.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).
- **Preço do ativo subjacente** - o preço do ativo subjacente.

![Designer opções do gráfico de posições 01](../../../../../../images/designer-graph-options-positions-01.png)

![Designer opções do gráfico de posições 02](../../../../../../images/designer-graph-options-positions-02.png)

## Valoração atual e pagamento no vencimento

Passe a cesta de opções e o preço atual do contrato futuro para o bloco **Posições (opções)**. Antes do teste, adicione o componente gráfico de mesmo nome. O exemplo usa uma opção de venda com preço de exercício de 105 000 e uma opção de compra com preço de exercício de 110 000.

Compare os pontos abaixo da primeira strike, entre as strikes e acima da segunda strike. Na data de vencimento, o valor intrínseco das opções entre as strikes é zero. Ao avaliar o resultado da posição, considere os premiums pagos. Para a avaliação atual, leva-se em conta o tempo restante.

![Duas curvas da posição por preço do ativo subjacente](../../../../../../images/designer-option-profile.png)

## Conteúdo recomendado

[Black-Scholes](black_scholes.md)
