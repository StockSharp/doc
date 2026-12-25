# Usar blocos

## Como construir a primeira ramificação

Encontre **Velas** na paleta e mova o bloco para a área do canvas. Adicione um **Indicador**, escolha seu tipo e período. Conecte a saída da vela ao entrada do indicador. Posicione o ponteiro sobre cada conector e verifique os tipos. Para verificação, não é necessário conectar comandos de negociação.

![Saída de velas e entrada do indicador na área de desenho](../../../images/designer-palette-connection.png)

Usar blocos não requer competências de programação. O processo de criação de uma estratégia consiste em combinar blocos e ligações (linhas), representando visualmente todo o fluxo de trabalho.

Pode adicionar uma nova estratégia premindo o botão **Adicionar** ![Designer Painel de circuitos 01](../../../images/designer-panel-circuits-01-button.png) no separador **Geral** e escolhendo **Estratégia**. Ou clicando com o botão direito do rato na pasta **Backtest** no painel **Esquemas** e premindo o botão **Adicionar** ![Designer Painel de circuitos 01](../../../images/designer-panel-circuits-01-button.png) no menu pendente:

![Designer Criação de uma estratégia 00](../../../images/designer-creation-of-strategy-00.png)

Depois de premir o botão **Adicionar** ![Designer Painel de circuitos 01](../../../images/designer-panel-circuits-01-button.png), aparecerá uma janela com a escolha do tipo de conteúdo para criar a estratégia:

![Designer Criação de uma estratégia 02](../../../images/designer-creation-of-strategy-02.png)

Para criar uma estratégia a partir de blocos, tem de selecionar o separador **Esquema**. Também pode escolher um modelo que será usado como esquema inicial.

Depois de premir **Confirmar**, aparecerá uma nova estratégia na pasta **Backtest** do painel **Esquemas**. Surgirá um novo separador com a estratégia na área de trabalho e, ao navegar para ele, o separador **Teste histórico** será aberto automaticamente no friso. No painel **Esquemas**, clicar com o botão direito do rato na estratégia abre um menu que permite renomear a estratégia, entre outras ações.

![Designer Criação de uma estratégia 01](../../../images/designer-creation-of-strategy-01.png)

O separador da estratégia é composto pelo painel **Esquema** ([Designer de estratégias](using_visual_designer/diagram_panel.md)), bem como por outros separadores que representam os [componentes gráficos](../user_interface/components.md) da estratégia, necessários para apresentar os resultados do teste da estratégia criada na área **Esquema**. As informações detalhadas sobre testes de estratégias são descritas na secção [Exemplo de testes históricos](../backtesting/getting_started.md).

## Conectar dois indicadores a uma mesma fonte de dados

Em uma nova planilha, adicione **Velas** e duas instâncias de **Indicador**. Para cada uma, selecione SMA. Defina os períodos para 10 e 80, respectivamente. Desenhe uma conexão separada a partir da saída de uma vela para a entrada de cada indicador. O segundo média móvel deve ser calculado na mesma vela, portanto, não conecte a entrada do segundo SMA à saída da primeira vela.

![Conexões separadas de m5 para SMA 10 e SMA 80](../../../images/designer-sma-shared-candle.png)

Selecione os dois indicadores um a um e verifique os períodos nas suas propriedades. Verifique o [passo a passo da transmissão da vela](../backtesting/debugging/step_by_step_execution.md). Quando os indicadores possuem saídas livres, este diagrama verifica os cálculos e não realiza ordens.

## Ver também

[Designer de estratégias](using_visual_designer/diagram_panel.md)
