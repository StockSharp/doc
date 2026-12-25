# Friso

## Como encontrar o comando necessário

Selecione **Comum → Dados de mercado**. Especifique o código, depois verifique a bolsa na linha encontrada. Este comando abre uma lista de referência. Para realizar cálculos, abra o documento da estratégia do **Esquemas** e navegue até **Teste histórico**. Se **Iniciar** estiver indisponível, verifique o documento ativo atual e o estado do cálculo anterior. Os comandos no grupo **Componentes** referem-se à estratégia selecionada.

![Busca de ativo por código e mercado](../../../images/designer-market-panel.png)

O principal elemento da interface de utilizador do [Designer](../../designer.md) é o **Friso**, que percorre a parte superior da janela da aplicação. O friso permite aceder rapidamente aos comandos necessários. Os comandos estão organizados em grupos lógicos, reunidos em separadores. Para navegar para o separador pretendido, basta clicar no respetivo título (nome). Cada separador está associado ao tipo de ação que está a ser executada.

1. O separador **Geral**, que abre por predefinição após o arranque, contém elementos que podem ser necessários na fase inicial de trabalho. A partir do separador **Geral**, pode abrir [Definições de ligações](../connections_settings.md), [Painel de esquemas](schemas.md), [Painel de registos](logs.md), [Carteiras](portfolios.md), [Mercados de negociação](boards.md), [Introdução](../market_data_storage/getting_started.md). Também no separador **Geral**, pode adicionar, abrir, eliminar, importar e exportar estratégias. Se quiser partilhar a sua estratégia com a comunidade, pode fazê-lo clicando no botão *Publicar*. O botão adjacente, *Estratégias disponíveis*, abre algoritmos publicados por si e por outros utilizadores. À direita, existem botões de serviço para chamar a ajuda, bem como para contactar-nos. Pode comunicar um problema ou escrever-nos no chat do Telegram.

![Designer friso 00](../../../images/designer-tape-00.png)

2. O separador **Teste histórico** abre automaticamente ao selecionar uma estratégia no painel [Esquemas](schemas.md). O separador **Teste histórico** contém os principais elementos para criar, depurar, testar e otimizar estratégias ([Criar uma estratégia](../strategies/using_visual_designer.md), [Exemplo de testes históricos](../backtesting/getting_started.md)). Também neste separador, a estratégia é iniciada para negociação real e são selecionados os componentes necessários para a sua estratégia: gráfico, livro de ordens, negócios, etc.

![Designer friso 01](../../../images/designer-tape-01.png)

3. O separador **Ao vivo** destina-se especificamente à negociação real. Os detalhes sobre as definições de ligação estão descritos em [Definições de ligação](../connections_settings.md). A negociação real com o [Designer](../../designer.md) é descrita em [Negociação em tempo real](../live_execution/getting_started.md).

![Designer friso 02](../../../images/designer-tape-02.png)

4. O separador **Nuvem**. O [Designer](../../designer.md) foi concebido para trabalhar com serviços de nuvem. O botão **Tarefas** mostra as *tarefas na nuvem* concluídas, e o botão **Instrumentos**, os instrumentos disponíveis na nuvem. No grupo **Remotamente**, um interruptor ativa o controlo remoto das estratégias através do bot do Telegram ([Painel de Controlo](../../telegram_services/control_panel.md)), e o botão **Canais** abre a lista de canais do Telegram para os quais o Designer envia mensagens. O controlo remoto não é ativado no modo offline e, enquanto o perfil não estiver ativado no bot do Telegram, o Designer propõe ir ao bot e abre a sua página.

![Designer friso 03](../../../images/designer-tape-03.png)

No macOS, os principais comandos do [Designer](../../designer.md) são duplicados na barra de menus do sistema: criação e abertura de estratégias, painéis, ligação, definições, compilação, depuração e ajuda com a janela **Sobre o programa**.

## Ver Também

[Área de trabalho](workspace.md)
