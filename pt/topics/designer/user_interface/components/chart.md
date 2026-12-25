# Gráfico

O componente **Gráfico** contém todos os cubos **Painel do gráfico** que estão na estratégia. Por exemplo, se a estratégia utilizar dois cubos **Painel do gráfico**, então no componente **Gráfico** são apresentados 2 gráficos, como na figura.

![Designer Painel de gráficos 04](../../../../images/designer-panel-graphics-04.png)

O canto superior esquerdo de cada gráfico mostra todos os elementos gráficos adicionados ao gráfico. Se desmarcar a caixa de verificação no elemento gráfico, o elemento fica oculto. Clicar no ícone de engrenagem abrirá as definições do elemento gráfico. Também pode configurar o elemento gráfico nas propriedades do cubo [Gráfico](../../strategies/using_visual_designer/elements/common/chart.md).

![Configurações da série de velas](../../../../images/designer-candle-series-settings.png)

## Escolher a representação dos preços

Abra o seletor de estilos na barra do gráfico. As velas e as barras OHLC mostram os quatro preços de cada período. Para comparar fechamentos sem as sombras das velas, escolha a linha de fechamento. Também pode traçar aberturas, máximas ou mínimas, usar um gráfico de área ou de ponto e figura.

![Perfil de clusters das velas](../../../../images/designer-cluster-profile.png)

Para um gráfico Box, as velas podem ser adicionalmente agrupadas; a ordem de agrupamento é definida nos campos: multiplicador do 2.º período, multiplicador do 3.º período.

![Gráfico de caixas com velas agrupadas](../../../../images/designer-box-chart.png)

O botão **Área de transferência (como imagem)** da barra de botões copia a imagem do gráfico para a colar numa mensagem ou num documento. Um clique direito na própria barra de botões abre a lista dos seus botões: a caixa desmarcada oculta o botão e a marcada volta a mostrá-lo; os botões mostrados são guardados juntamente com o gráfico. A janela de definições do gráfico, a cruz e as teclas de deslocamento e de escala são descritas na secção [Gráfico](../../../terminal/user_interface/components/chart.md) do Terminal.

## Marcar um movimento de preço

Para rever uma entrada após o teste, abra as ferramentas de desenho e marque entrada, risco e alvo. O [guia do gráfico](../../../terminal/user_interface/components/chart.md) explica canais, níveis de Fibonacci, posições e edição de figuras.

Após a conclusão de um teste histórico, pode adicionar e mover desenhos no gráfico. Faça duplo clique num desenho para abrir as suas definições. Ao iniciar um novo teste histórico, os desenhos anteriores são eliminados.

Abra o menu de figuras à esquerda do gráfico de resultados. Escolha ABCD e marque quatro inversões. Pode rodear a entrada com o lápis ou realçar parte do movimento com o marcador.

[Barra e ferramentas de desenho](../../../api/graphical_user_interface/charts/candle_chart_panel.md)

![Designer elemento gráfico 03](../../../../images/designer-schedule-03.png)

## Inspeccionar um sinal em duas áreas de gráfico

Mova o oscilador para uma área separada e conecte-o ao mesmo fluxo de vela. Atribua cores de linha e nomes de série distintos. Arraste o divisor de área para aumentar a altura do oscilador. Arrastar a escala de preço altera a escala do eixo.

Defina o ponteiro da vela e compare o tempo na legenda com a tabela de negociações. No exemplo, a compra às 18:26 no valor de 324,91 ocorre dentro da vela de cinco minutos que começa às 18:25. Se o marcador fechar a linha, oculte temporariamente a série na legenda.

![Velas, médias móveis e execuções no gráfico](../../../../images/designer-signal-chart.png)

## Conteúdo recomendado

[Ordens](orders.md)
