# Gráfico

![Designer Painel de gráficos 00](../../../../../../images/designer-panel-graphics-00.png)

O cubo **Painel de gráfico** envia dados para uma área do painel [Gráfico](../../../../user_interface/components/chart.md). Selecione o cubo e abra **Configurações avançadas**. As séries ficam no grupo **Elementos do gráfico**.

Clique em **Adicionar** (+) na linha de velas, indicadores, ordens ou negócios. Conecte a fonte de dados à nova entrada do cubo.

![Adicionar uma série](../../../../../../images/designer-panel-graphics-01.png)

Selecione uma série na linha correspondente e clique em **Propriedades**. Clique em **OK** para aplicar as alterações.

![Configurações de uma série do gráfico](../../../../../../images/designer-panel-graphics-03.png)

Selecione uma série e clique em **Remover** (×). A entrada da série e sua conexão são removidas.

![Remover a série selecionada](../../../../../../images/designer-panel-graphics-02.png)

As linhas horizontal e vertical mostram a quantidade de eixos em cada direção. Clique no lápis (**Editar**) para abrir a lista de eixos. Clique na seta circular (**Redefinir**) para remover os eixos adicionais e manter o padrão.

![Designer Painel de gráficos 04](../../../../../../images/designer-panel-graphics-04.png)

O painel [Gráfico](../../../../user_interface/components/chart.md) apresenta todos os dados recebidos nos cubos **Painel do gráfico**. Para diferentes séries de velas, tem de usar diferentes cubos **Painel do gráfico**. Nesse caso, os gráficos serão colocados uns sobre os outros, mas apenas os elementos gráficos correspondentes (série de velas, indicador, negócios, etc.) serão apresentados em cada um. O exemplo mostra que o gráfico superior apresenta velas, dois indicadores e negócios, que correspondem a quatro parâmetros de entrada do cubo superior. No gráfico inferior são mostradas apenas velas. Para mais informações sobre o painel [Gráfico](../../../../user_interface/components/chart.md), consulte a secção [Gráfico](../../../../user_interface/components/chart.md).

## Como conectar a primeira série

No **Painel de gráfico**, adicione uma série de velas. Conecte a saída **Velas** à entrada recém-aparecida e abra o componente **Gráfico**. Após iniciar o aplicativo, passe o mouse sobre uma vela específica. Na legenda, verifique os valores de abertura, máxima, mínima, fechamento e volume em relação [aos dados desse intervalo](../../schema_samples/display_candles_on_chart.md).

![Hora, preços e volume na legenda da vela](../../../../../../images/designer-candle-legend.png)

## Conteúdo recomendado

[Cruzamento](crossing.md)
