# Velas

![Captura de ecrã de Velas](../../../../../../images/designer-candles-00.png)

Este bloco é usado para construir velas para um instrumento especificado.

### Conectores de entrada

- **Instrumento** - o instrumento para o qual as velas devem ser construídos com os parâmetros indicados.

### Conectores de saída

- **Velas** - as velas construídas.

### Parâmetros

- **Série** - o tipo da série de velas e os parâmetros para o tipo especificado;
- **Apenas formadas** - passar para a saída apenas velas totalmente formadas ou qualquer alteração;
- **Período menor** - construir velas a partir de um período menor;
- **Subscrever por sinal** - subscrever dados apenas depois de receber um sinal de acionamento.

## Por que a última vela pode estar faltando?

Em um histórico curto, desmarque a opção **Apenas formados** e execute novamente o teste. Compare o horário de abertura e o volume da última vela com o resultado quando a opção está habilitada. A vela ativa pode mudar várias vezes durante a conclusão do intervalo. Uma nova atualização da mesma vela não pode ser considerada uma nova vela final. Veja [Construção de Vela a partir de Ticks](../../../../videos/candles_build_ticks.md).

## Ver também

[Level 1](level_1.md)
