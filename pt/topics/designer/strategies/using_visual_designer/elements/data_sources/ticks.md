# Ticks

![Designer fonte de ticks](../../../../../../images/designer-ticks-00.png)

Este bloco é usado para receber dados **Tique** de um instrumento.

### Conectores de entrada

- **Instrumento** – instrumento para o qual são necessárias as recepções de ticks.

### Conectores de saída

- **Tique** - uma transação tick.

### Parâmetros

- **Subscrever por sinal** - subscrever dados apenas depois de chegar um sinal de acionamento.

## Volume máximo dentro de um minuto

Conecte o fluxo de ticks a um elemento que armazena o volume máximo do minuto atual. Quando o minuto mudar, reinicie o contador a zero. No exemplo do tutorial, são encontradas duas operações com volume de 105. Ao selecionar apenas volumes estritamente maiores, apenas o preço da primeira operação permanece. Se a igualdade for permitida, o segundo evento substituirá o preço. Detalhes vistos em [exemplo de estratégia](../../../../videos/strategy_max_volume.md).

![Preço do negócio selecionado na saída do bloco personalizado](../../../../../../images/designer-largest-tick.png)

## Ver também

[Índice](index.md)
