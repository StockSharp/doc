# Panel de Diagrama

Na aba **Comum**, clique em **Esquemas**. Selecione a pasta, depois clique duas vezes no nome da estratégia ou elemento. O editor abrirá no centro. Se vários exemplos tiverem o mesmo nome, compare seus ícones e descrições. Por exemplo, o esquema **Sma** tem um ícone com blocos conectados.

![Descrição completa da estratégia em uma linha](../../../images/designer-single-line-description.png)

## Pesquisa e Descrição

Clique na árvore e pressione **Ctrl+F**. A busca considera o nome, descrição, identificador e tipo. Pressione **Esc** para fechar a barra de busca e visualizar novamente a árvore inteira.

A coluna **Descrição** ajusta sua largura de acordo com o conteúdo. Textos longos permanecem em uma única linha. Se apenas uma parte for visível, expanda a panela ou role horizontalmente. Para editar a descrição, clique duas vezes na célula, insira o texto e pressione **Enter**. Os valores dos parâmetros da estratégia permanecem inalterados.

## Como testar uma ideia em cópias

1. No pasta **Teste histórico**, encontre o diagrama parado **Sma**. Clique com o botão direito nele e selecione **Copiar**.
2. Abra o menu de contexto na nova linha, escolha **Renomear**, digite **SMA Teste** e pressione **Enter**. Verifique o nome na árvore e na aba do editor.

![Nova cópia da estratégia na árvore de testes históricos](../../../images/designer-strategy-copy.png)

3. Na aba da cópia, selecione a média móvel superior. Altere o período de 20 para 15. Abra o diagrama original e selecione o mesmo indicador. O período deve continuar em 20.
4. Para remover a versão de avaliação, localize-a pela palavra **Teste**. Compare a linha destacada com o cabeçalho da aba e selecione **Excluir** no menu de contexto dessa linha. Pressione **Esc** e verifique que o diagrama original permanece.

## O que está armazenado nas pastas

| Pasta | O que você pode fazer nela |
| --- | --- |
| **Teste histórico** | Crie uma estratégia [a partir de blocos](../strategies/using_visual_designer.md), [escreva código](../strategies/using_code.md) ou [carregue uma biblioteca](../strategies/using_dll.md). |
| **Em tempo real** | Abra a [cópia de negociação](../live_execution/getting_started.md), verifique o instrumento e o portfólio, inicie ou pare a estratégia. |
| **Elementos próprios** | Assemble [bloco composto](../strategies/using_visual_designer/composite_elements.md). Ele aparecerá no grupo da paleta correspondente. Múltiplas instâncias do bloco podem ser usadas em um único diagrama com parâmetros diferentes. |
| **Indicadores** | Escreva um [indicador no editor](../strategies/using_code/csharp/create_own_indicator.md) ou [carregue um DLL](../strategies/using_dll/create_element_and_indicator.md). Para usá-lo em um diagrama, selecione seu tipo nas configurações do bloco [Indicador](../strategies/using_visual_designer/elements/common/indicator.md). |
| **Remotamente** | Abra uma estratégia no servidor, inicie ou pare-a. Você pode fechar uma posição para uma estratégia ativamente executando. |

## Como adicionar um elemento

Clique com o botão direito no diretório desejado e selecione **Adicionar**. Para uma estratégia, você também pode escolher **Comum → Adicionar → Estratégia**. As abas disponíveis dependem do tipo de elemento. Por exemplo, para um indicador, as abas incluem código e DLL.

    ![Escolha do método de criação da estratégia](../../../images/designer-panel-circuits-04.png)

Se o botão **DLL** na aba **OK** não estiver disponível, leia a mensagem abaixo das abas. Verifique se a biblioteca foi carregada e contém o tipo apropriado.

## Ver Também

[Painel de registos](logs.md)
