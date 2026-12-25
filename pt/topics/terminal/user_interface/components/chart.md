# Gráfico

O componente **Gráfico** permite desenhar velas e indicadores para o instrumento selecionado.

![Terminal Painel de gráficos 00](../../../../images/terminal-panel-graphics-00.png)

No Avalonia, a barra de ferramentas fica à esquerda do gráfico. Se a janela for baixa, coloque o ponteiro sobre a barra e use a roda do rato. O último botão mostra todo o período carregado.

Escolha no topo a representação do preço e o intervalo das velas. **ƒx** abre o menu para adicionar elementos. O ícone com duas áreas e um sinal de mais acrescenta uma área abaixo do gráfico, por exemplo para um indicador.

No centro ficam a linha de tendência, a retração de Fibonacci, o lápis e o marcador. Clique no ícone das figuras abaixo do marcador para escolher outra ferramenta de desenho.

Clique em **…** na parte inferior para mostrar a legenda e a mira, alterar a escala, copiar a imagem ou guardá-la em PNG. Os comandos de negociação dependem da aplicação.

Use o menu **ƒx** ou clique com o botão direito na área desejada do gráfico para adicionar velas, indicadores, ordens ou negócios próprios.

O canto superior esquerdo de cada gráfico mostra todos os elementos gráficos adicionados ao gráfico. Se desmarcar a caixa de seleção de um elemento gráfico, esse elemento fica oculto.

Ao clicar no ícone de engrenagem, são abertas as definições do elemento gráfico.

![Configurações da série de velas](../../../../images/terminal-candle-series-settings.png)

## Como carregar velas anteriores

Clique em uma área vazia do gráfico e pressione **Home**. Ao atingir a extremidade esquerda dos dados carregados, o Terminal solicita um trecho anterior do histórico à fonte. Aguarde a resposta. Para ver o novo início, pressione **Home** de novo ou arraste o gráfico para a direita a partir de um espaço entre velas.

No gráfico de meia hora, a primeira data visível passou de 10 de dezembro para 29 de novembro e, na rolagem seguinte, para 19 de novembro. Confira o eixo de tempo e o intervalo na legenda. O zoom também altera o número de velas visíveis.

![Velas de trinta minutos após carregar dados anteriores](../../../../images/terminal-chart-older-history.png)

A tecla **End** retorna às últimas velas. Se o início não se mover, verifique o foco do gráfico, a conexão e se a fonte possui histórico anterior. As linhas dos indicadores nos dados carregados podem aparecer após as velas, pois é necessário o período completo para o cálculo.

## Configurações de séries de indicadores e área do gráfico

Abra o engrenagem na legenda. Comece com o período e a cor da linha. Para campos adicionais, ative **Configurações avançadas**. Duas instâncias do mesmo indicador podem ser diferenciadas pelo período na etiqueta e pela cor.

![Período e cor de uma das duas médias móveis](../../../../images/terminal-indicator-basic.png)

Ajuste a altura da área entre os gráficos. Arraste a escala de preços para alterar a escala vertical. Para comparar temporariamente as séries, desmarque o item da legenda. Para restaurar a linha, marque novamente o mesmo item da legenda sem reconfigurar.

## Negociação a partir do gráfico

A partir do gráfico é possível registar, mover e cancelar ordens. Primeiro, ativa-se o interruptor **Colocar ordens a partir do gráfico** no menu **…** e, nas suas definições pendentes, indicam-se o **Instrumento**, o **Portfólio** e o volume da ordem.

- Uma ordem de compra regista-se com a combinação **Ctrl+botão esquerdo do rato** sobre um preço do gráfico, e uma ordem de venda, com **Ctrl+botão direito do rato**.
- As ordens ativas próprias são desenhadas no gráfico como linhas nos seus preços. Uma linha pode ser arrastada para outro preço e a ordem é movida; a cruz junto à linha cancela a ordem. O botão **Cancelar ordens** cancela todas as ordens do gráfico.
- O botão **Mostrar painel de entrada de ordens rápidas** mostra por cima do gráfico um painel com os botões **Vender** ao melhor preço de compra e **Comprar** ao melhor preço de venda, o spread entre eles e o volume da ordem. O painel pode ser arrastado para qualquer sítio do gráfico.

![Terminal Painel de gráficos 01](../../../../images/terminal-panel-graphics-01.png)

> [!WARNING]
> As ordens do gráfico são enviadas diretamente à bolsa sem confirmação. Esconder o painel de entrada rápida mantém a funcionalidade de negociação com o mouse. Após a verificação, desmarque a bandeira **Colocar ordens a partir do gráfico** e verifique a lista de ordens ativas.

## Definições do gráfico

O botão **Configurações** do menu **…** abre a janela de definições de todo o gráfico: deslocamento automático e escala automática, legenda, área de visualização, cruz, dica, valores nos eixos, estatísticas de FPS e o fuso horário com que a escala de tempo é legendada.

Clique com o botão direito no painel para ocultar ou exibir os botões adicionais. O gráfico mantém esta configuração.

O botão **Área de transferência (como imagem)** copia a imagem do gráfico para a colar numa mensagem ou num documento. Um clique direito num elemento do gráfico abre um menu com as opções **Parâmetros de elemento…** e **Excluir**; no menu da área do gráfico estão **Configurações → Área do gráfico…** e **Remover painel**. O painel por baixo do gráfico também se fecha com a cruz do seu título.

O gráfico desloca-se com as setas **←** e **→**, as teclas **Home** e **End** vão para o início e para o fim dos dados, e **+** e **−** alteram a escala.

A roda do rato altera a escala em torno do ponteiro. Mantenha **Shift** premida ao rodar a roda para deslocar o intervalo de tempo ou **Ctrl** para deslocar o intervalo de preços. Arraste a partir de uma zona livre do gráfico com o botão esquerdo do rato para deslocar a vista nos dois eixos.

Faça duplo clique numa zona livre do gráfico ou no eixo do tempo para mostrar todos os dados carregados. Faça duplo clique no eixo de preços para o ajustar aos dados visíveis, mantendo o intervalo de tempo selecionado.

![Terminal Painel de gráficos 02](../../../../images/terminal-panel-graphics-02.png)

## Escolher a representação dos preços

Abra o seletor de estilos na barra do gráfico. As velas e as barras OHLC mostram os quatro preços de cada período. Para comparar fechamentos sem as sombras das velas, escolha a linha de fechamento. Também pode traçar aberturas, máximas ou mínimas, usar um gráfico de área ou de ponto e figura.

Para usar o gráfico de caixa ou o perfil de cluster, ative **Perfil de volume** ao adicionar a série de velas. Ao construir as velas a partir de negócios, a série incluirá o volume de cada nível de preço.

![Estilos de velas no Terminal](../../../../images/designer-schedule-04.png)

Para um gráfico Box, as velas também podem ser agrupadas; a ordem de agrupamento é definida nos campos: multiplicador do 2.º período e multiplicador do 3.º período.

![Agrupamento do gráfico de caixa](../../../../images/designer-schedule-05.png)

## Marcar um movimento de preço

Abra as **Ferramentas de desenho** na barra do gráfico. Coloque todos os pontos de uma figura no mesmo painel. Se houver um indicador abaixo do gráfico de preços, termine o desenho no painel de preços.

- **Canal paralelo.** Clique em duas mínimas para definir o primeiro limite. Clique em uma máxima para definir a largura do canal. Para traçar um limite horizontal, use o canal com um lado plano.
- **Retração de Fibonacci.** Marque o início e o fim do movimento. Para uma extensão, defina o terceiro ponto no fim da retração. O menu inclui ainda zonas temporais, arcos, círculos e cunhas.
- **Posição comprada ou vendida.** Marque entrada, nível de risco e alvo. A figura exibe a relação entre risco e retorno potencial. O desenho não envia ordens.

No gráfico de um minuto de `BTCUSDT@BNBFT`, o canal à esquerda marca uma alta. À direita, a distância da entrada até o alvo da posição comprada é 1,5 vez a distância até o nível de risco.

![Canal paralelo e zonas de risco e retorno no gráfico de velas](../../../../images/chart-channel-risk.png)

Mude a mesma série para a linha de fechamento. Marque o início de uma queda e depois a mínima. O nível de 50% fica no meio dos dois preços.

![Níveis de retração de Fibonacci na linha de fechamento](../../../../images/chart-close-fibonacci.png)

### Padrões e pontos de ancoragem

Escolha **ABCD** nos padrões harmónicos. Marque quatro inversões de preço pela ordem A, B, C e D. Para **XABCD**, comece por X. O triângulo de Elliott tem seis pontos, de 0 a E. Coloque todos os pontos da figura na mesma área.

![Os quatro pontos de ABCD com a borracha ativa à esquerda](../../../../images/gui-chart-panel-tools.png)

Em **Fibonacci**, selecione os círculos. O primeiro ponto define o centro e o segundo, o raio exterior. Para criar um setor, indique o centro e os dois lados do ângulo. Para um arco, indique as extremidades e ajuste a curvatura com o terceiro ponto.

![Círculos de Fibonacci à esquerda e setor à direita](../../../../images/chart-fibonacci-circles.png)

### Desenhar à mão livre e apagar

Arraste o lápis mantendo premido o botão esquerdo do rato. O marcador deixa um traço translúcido que permite ver as velas. Para uma linha poligonal, marque os vértices e prima **Enter**.

![Máximos destacados e mínimos traçados a lápis](../../../../images/chart-freehand.png)

Clique numa linha com a borracha ou arraste-a sobre vários desenhos. Prima **Esc** para sair. O caixote do lixo apaga todos os desenhos editáveis. Bloqueie na lista de desenhos os que pretende conservar. **Ctrl+Z** repõe o grupo de uma só vez e **Ctrl+Y** repete a eliminação.

### Editar um desenho

Selecione a figura e arraste um ponto de ancoragem. Um clique duplo abre os parâmetros. Na lista de desenhos, localize objetos sobrepostos, oculte, bloqueie ou duplique cada figura.

**Esc** cancela o desenho em andamento. **Delete** remove a seleção.

![Desenhos no gráfico do Terminal](../../../../images/terminal-chart-annotations.png)

## Consulte também

[Ordens](../../../designer/user_interface/components/orders.md)
