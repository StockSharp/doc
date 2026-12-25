# Cotação de opções

![Captura de ecrã de Cotação de opções](../../../../../../images/designer-quoting-00.png)

O cubo é usado para cotar opções de acordo com os parâmetros especificados.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).
- **Volume** - o volume de cotação.

### Conectores de saída

- **Ordem** - a ordem registada que pode ser usada para obter negócios sobre ela usando o elemento **Negócios** pela ordem e apresentá-la no gráfico usando o cubo **Painel do gráfico**.

### Parâmetros

- **Cotação** - o parâmetro pelo qual a cotação será executada. Pode assumir os valores **Volatilidade** (o volume de cotação seguirá os limites de volatilidade especificados) ou **Preço teórico** (o volume de cotação seguirá os limites especificados do preço teórico).
- **Direção** - a direção da cotação pode assumir os valores compra e venda.
- **Mínimo** - o valor mínimo da volatilidade ou do preço teórico.
- **Máximo** - o valor máximo da volatilidade ou do preço teórico.

## Como verificar os limites de cotação no emulador

Em um teste offline com dados históricos, selecione `RIM5@FORTS` como o instrumento subjacente. Envie o modelo de opção de chamada e o volume para o bloco de preços. Verifique a tabela de ordens para confirmar que a ordem é para a opção.

Para verificar, defina duas desvios de preço em relação ao preço teórico, por exemplo −600 e −540 pontos. Para cada mudança de preço, compare o novo intervalo com o estado atual da ordem existente. Verifique separadamente sua reposição e sua própria execução.

![Conexões e ajustes do bloco de cotação de opções](../../../../../../images/designer-option-quote.png)

## Conteúdo recomendado

[Preços de exercício](strikes.md)
