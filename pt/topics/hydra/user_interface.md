# Interface do programa

A janela do [Hydra](../hydra.md) é composta pelo menu, pela barra de comandos por baixo dele, pelos painéis **Tarefas** e **Análise** à esquerda, pelo painel **Registros** em baixo e pelos documentos ao centro: painéis de fontes, de ferramentas e de dados de mercado. Na parte inferior da janela está a barra de estado.

![Hydra • Binance, ByBit A, ByBit B](../../images/hydra-user-interface-00.png)

## Menu

- **Arquivo** — adição de [fontes](data_sources.md) e ferramentas, [definições gerais](misc/settings.md), [definições de proxy](misc/network_settings.md), [reposição das definições](misc/settings_reset.md) e saída.
- **Dados de mercado** — painéis para ver os dados de mercado do armazenamento: instrumentos, mercados, negócios, livros de ordens, velas, registo de ordens, Level 1, notícias, transações, posições, bem como o [gráfico](working_with_data/chart.md), a análise e o quadro de opções.
- **Importar** — [importação](importing.md) de dados a partir de ficheiros, [sincronização](misc/synchronization.md) do armazenamento e construção do seu índice.
- **Servidor** — [modo de servidor](server_mode/settings.md): ativação, definições de rede, utilizadores e subscrições dos clientes.
- **Remotamente** — controlo remoto do Hydra através do bot do Telegram ([Painel de Controlo](../telegram_services/control_panel.md)) e a janela **Canais** com a lista de canais do Telegram para os quais o Hydra envia mensagens.

Clique no globo na barra de título para mudar o idioma. Ao lado ficam os botões para mudar o tema e contatar o suporte. Consulte a versão do Hydra em **Arquivo → Sobre o programa**.

No macOS, o menu passa para a barra de menus do sistema.

## Barra de comandos

A barra de ferramentas abaixo do menu permite iniciar e parar tarefas, adicionar fontes, abrir a lista de instrumentos e ver os dados em uma tabela ou em um [gráfico](working_with_data/chart.md).

## Tarefas

No painel **Tarefas** à esquerda, as tarefas estão organizadas nos grupos **Fontes** e **Ferramentas**. Cada grupo mostra o número de tarefas e um botão **+** que adiciona uma nova. Cada tarefa tem um ponto (verde se a tarefa estiver ativada), um ícone, o nome, uma linha com o seu estado atual e um interruptor; o ícone do relógio indica que a tarefa tem um horário de trabalho definido. Um duplo clique abre o painel da tarefa, e um clique direito, um menu com as opções **Abrir** e **Excluir**.

![Tarefas • Fontes](../../images/hydra-user-interface-01.png)

Enquanto não houver nada aberto no centro da janela, aí é apresentado o ecrã de boas-vindas com os botões **Adicionar fontes** e **Adicionar ferramentas**.

Enquanto decorre um trabalho longo, por exemplo, a leitura de um armazenamento grande ou a adição de uma fonte, a janela fica coberta por uma camada semitransparente com a descrição do que está a ser feito.

## Painel da tarefa

Expanda a linha de um instrumento para ver o período, o estado e a quantidade de registros de cada tipo de dado. Selecione uma linha e ajuste as datas abaixo da tabela. Você pode definir períodos diferentes para **Ticks** e para as velas **m5**. O painel à direita contém as configurações de conexão e da tarefa.

![Binance • Tipos de dados](../../images/hydra-user-interface-02.png)

## Barra de estado

A barra de status mostra a quantidade de instrumentos, o estado da conexão e os contadores dos dados recebidos. À direita aparecem a operação atual e o uso de memória.

## Ver também

[Primeiro arranque](first_start.md)

[Fontes de dados](data_sources.md)
