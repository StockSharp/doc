# Apresentar velas no gráfico

Para enviar velas de um instrumento para um gráfico, pode ser utilizado o seguinte esquema:

![Designer Exibição das velas no gráfico 00](../../../../../images/designer-conclusion-of-candles-on-chart-00.png)

Para o cubo [Variável](../elements/data_sources/variable.md), é selecionado o tipo de dados **Instrumento**. Se o instrumento não for especificado, mas a opção **Parâmetros** do grupo de propriedades **Geral** estiver definida, este será retirado da estratégia e passado para o cubo [Velas](../elements/data_sources/candles.md). Para o cubo [Velas](../elements/data_sources/candles.md), são especificadas as definições para construir velas de 5 minutos e passar apenas velas totalmente formadas.

Para o cubo [Gráfico](../elements/common/chart.md), foi adicionado um elemento gráfico com tipo de vela, para o qual o parâmetro de entrada foi adicionado automaticamente.

Depois de adicionar os elementos gráficos necessários ao painel do gráfico, é adicionada a ligação dos elementos [Velas](../elements/data_sources/candles.md) e [Gráfico](../elements/common/chart.md), através da qual as velas construídas serão passadas para apresentação no gráfico.

## Verificação de intervalo

Para reconstruir uma vela de cinco minutos, use cinco velas consecutivas de um minuto a partir do início do intervalo. Use a abertura da primeira, o fechamento da última, a máxima e a mínima de todo o intervalo. Some os volumes. Se houver divergência, confira o fuso horário, o horário de abertura e o estado da [vela](../elements/data_sources/candles.md).

## Conteúdo recomendado

[Obter o melhor preço para o instrumento](get_best_price_for_instrument.md)
