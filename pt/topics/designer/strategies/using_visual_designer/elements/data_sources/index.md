# Índice

![Designer Índice 00](../../../../../../images/designer-index-00.png)

O cubo é usado para criar o seu próprio índice. 

### Conectores de saída

- **Instrumento** - o índice calculado, representado como um **instrumento**.

### Parâmetros

- **Índice** - a fórmula matemática de uma combinação de vários instrumentos (por exemplo, (AAPL@NASDAQ+10)\*(abs(20\/GOOG@NYSE)).
- **Ignorar erros** - o sinalizador definido indica que os erros serão ignorados ao calcular o índice.
- **Calcular informação alargada** - o sinalizador definido indica que, ao calcular o índice, além da informação básica (Volume total, Preço de abertura, Preço de fecho, Preço máximo, Preço mínimo), será calculada a informação alargada (Volume financeiro total das transações, Volume de abertura, Volume de fecho, Volume máximo, Volume mínimo).

As fórmulas matemáticas disponíveis são semelhantes às do cubo [Fórmula](../common/formula.md).

## Dois preços e um índice

Para `SBER@MICEX` e `GAZP@TQBR`, pegue velas de cinco minutos do mesmo período de tempo. Subtraia o dobro do preço de fechamento de GAZP do preço de fechamento de SBER. Verifique manualmente os primeiros dois pontos. O cálculo do índice não envia ordens.

Para [verificar duas posições](../../../../videos/pair_trading.md) no simulador, utilize cotações sincronizadas. Se uma fonte atualizar depois, verifique se os preços estão dentro do mesmo [intervalo de sincronização](../common/sync.md).

![Duas fontes sincronizadas e ramos da estratégia de pares](../../../../../../images/designer-pair-index.png)

## Conteúdo recomendado

[Variável](variable.md)
