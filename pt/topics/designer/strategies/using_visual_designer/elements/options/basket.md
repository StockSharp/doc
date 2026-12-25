# Cesta

![Designer cesto Black-Scholes 00](../../../../../../images/designer-black-basket-00.png)

Este bloco é usado para criar um modelo de precificação de opções.

### Conectores de entrada

- **Opções** - os strikes para os quais o modelo tem de ser criado.

### Conectores de saída

- **Modelo** - o modelo de precificação (por exemplo, Black-Scholes).

### Parâmetros

- **Modelo Black** - um sinalizador que indica se deve ser criado um modelo Black-Scholes.

![Designer cesto Black-Scholes 01](../../../../../../images/designer-black-basket-01.png)

## Como verificar o delta total

Adicione opções sobre um único instrumento fundamental ao carrinho. Para verificação, utilize um ponto de cálculo, preços de exercício e volatilidades idênticos. Multiplique o delta de cada contrato pela sua posição, levando em conta o sinal, e some os resultados. Leve em consideração a posição no instrumento fundamental se este estiver incluído no cálculo.

Um timestamp pode corresponder a múltiplas atualizações. Verifique o estado final após o processamento das duas ordens consultando as tabelas **Negócios** e **Posições**.

![Cálculo do delta de uma cesta de opções](../../../../../../images/designer-basket-delta.png)

## Ver também

[Black-Scholes](black_scholes.md)
