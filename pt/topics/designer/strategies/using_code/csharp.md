# Usar C#

A criação de estratégias a partir de código destina-se a utilizadores que preferem trabalhar com código C#. Ao contrário dos diagramas, estas estratégias não são limitadas em capacidades, e qualquer algoritmo pode ser descrito.

O processo de criação de uma estratégia ocorre diretamente no [Designer](../../../designer.md) ou num ambiente de desenvolvimento **C#** (os mais populares são **Visual Studio** e **JetBrains Rider**), usando uma biblioteca para o desenvolvimento profissional de robôs de negociação em **C#** e a [API](../../../api.md).

Pode adicionar uma nova estratégia premindo o botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png) no separador **Comum** e escolhendo **Estratégia**. Ou clicando com o botão direito na pasta **Backtest** no painel **Esquema** e premindo o botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png) no menu pendente:

![Designer Criação de uma estratégia 00](../../../../images/designer-creation-of-strategy-00.png)

Depois de premir o botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01-button.png), aparecerá uma janela com a escolha do tipo de conteúdo para criar a estratégia:

![Designer criação de elemento com código-fonte 00](../../../../images/designer-creation-of-element-containing-source-code-00.png)

Para criar uma estratégia a partir de código C#, é necessário selecionar o segundo separador. Também pode escolher um modelo que será usado como código inicial.

Depois de premir **Confirmar**, uma nova estratégia aparecerá na pasta **Backtest** do painel **Esquema**, de forma semelhante à criação de uma estratégia a partir de [diagramas](../using_visual_designer.md). As ações para eliminar ou mudar o nome da estratégia também são semelhantes.

Mas, em vez de um diagrama, será apresentado um editor de código C#:

![Designer criação de elemento com código-fonte 01](../../../../images/designer-creation-of-element-containing-source-code-01.png)

O [guia do editor e depurador](editor.md) mostra como executar uma estratégia passo a passo com dados históricos e inspecionar as variáveis.

O separador do editor de código é composto pelos painéis **Código-fonte** e **Lista de erros**. O painel **Código-fonte** contém o próprio editor de código C#. Na parte superior, existe uma barra de ferramentas onde é possível ativar ou desativar o destaque de elementos como **Linha atual**, **Número da linha**, etc. Para aumentar o tamanho da letra, pode usar a combinação CTRL+MouseWheel.

O painel **Lista de erros** é uma tabela com uma lista de erros no código; um duplo clique numa linha move automaticamente o cursor no painel **Código-fonte** para a localização do erro. Além disso, os erros e avisos de compilação são sublinhados com uma linha ondulada diretamente no texto do código.

Ao editar o código, o ícone ![Designer Criação do cubo com código-fonte 03](../../../../images/designer-creation-of-element-containing-source-code-03.png) aparece no canto inferior direito da **Lista de erros**. Indica que a compilação anterior está desatualizada. O Designer compila automaticamente o código após uma pausa na edição. O ícone desaparece após uma compilação bem-sucedida.

Executar a estratégia em [teste histórico](../../backtesting/user_interface.md), em [modo ao vivo](../../live_execution/getting_started.md) e outras operações é semelhante ao funcionamento de uma estratégia criada a partir de diagramas.
