# Level 1

![Designer Nível 1 00](../../../../../../images/designer-level-1-00.png)

Este bloco é usado para receber dados **Nível 1** de um instrumento.

### Conectores de entrada

- **Instrumento** - o instrumento para o qual é necessário receber dados **Nível 1**.

### Conectores de saída

- **Alteração** - valores **Nível 1** do parâmetro monitorizado.

### Parâmetros

- **Valor** - o parâmetro **Nível 1** que tem de ser monitorizado.
- **Subscrever por sinal** - subscrever dados apenas depois de chegar um sinal de acionamento.

## Dois lados do preço

Selecione a melhor compra e a melhor venda de duas fontes para um instrumento. Envie as atualizações para [Sincronização](../common/sync.md). Calcule a diferença entre venda e compra apenas após receber o par. Antes da primeira compra, o preço de venda ainda não define a diferença.

![Verificação das melhores ofertas antes do cálculo do diferencial](../../../../../../images/designer-level-one-spread.png)

## Ver também

[Ticks](ticks.md)
