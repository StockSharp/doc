# Menu principal

Por baixo do título da janela do [Terminal](../../terminal.md) está a barra de menus: **Conectar**, **Configurações**, **Vista** e **Ferramentas**. No fim da barra está o botão **Conectar**: liga o Terminal a todas as [ligações configuradas](../connection_settings.md) e, enquanto a ligação está estabelecida, chama-se **Desconectar**. Enquanto o Terminal está ligado, as definições das ligações e do emulador não estão disponíveis.

Na barra de título pode mudar o idioma e o tema, abrir a ajuda, comunicar um problema ou contactar a equipa da StockSharp.

![Terminal menu principal 00](../../../images/terminal-main-menu-00.png)

## Opções do menu

- **Conectar**: ligação e desligamento, [definições das ligações](../connection_settings.md) e definições do emulador, que executa as ordens com dados de mercado reais sem as enviar para o mercado.
- **Configurações**: [definições gerais](../settings/common_settings.md) do programa; **Salvar layout** e **Redefinir layout**, que devolve os painéis às suas posições originais; [reposição das definições](../settings/reset_settings.md); as janelas **Instrumentos e conexões** e **Portfólios e Conexões**, nas quais se atribui a um instrumento ou a uma carteira a ligação através da qual é negociado. Consulte a versão do Terminal em **Sobre o programa**.
- **Vista** — criação e renomeação de [área de trabalho](workspace.md), alteração do tema e abertura de painéis: [Registros](logs.md), [Portfólios](portfolios.md), [Bolsa](board_editor.md), **Dados de mercado**, [Notícias](components/news.md) e [Riscos](risk_management.md).
- **Ferramentas**: **Criar novo instrumento**, **Novo instrumento de índice** a partir de vários instrumentos e **Instrumento contínuo** a partir de futuros de diferentes vencimentos; o instrumento criado aparece de imediato em [Instrumentos](components/instruments.md) da área aberta.

![Terminal menu principal 01](../../../images/terminal-main-menu-01.png)

## Teclas de atalho

| Teclas | Ação |
|---|---|
| **F5** | ligar ou desligar |
| **Ctrl+Shift+C** | definições das ligações |
| **Ctrl+S** | guardar a disposição |
| **Ctrl+T** | mudar o tema |
| **F1** | abrir a ajuda |
| **Alt+C**, **Alt+S**, **Alt+V**, **Alt+T** | abrir os menus **Conectar**, **Configurações**, **Vista**, **Ferramentas** |
| **F9** | comprar ao mercado no ticket ativo [Comprar/Vender](components/buy_sell.md) |
| **F10** | vender ao mercado no ticket ativo |
| **Esc** | No menu aberto — fechar o menu. Em um ticket ativo — cancelar todas as ordens |

O ticket ativo é o ticket do painel **Comprar/Vender** da área de trabalho aberta nesse momento. As teclas **F9**, **F10** e **Esc** não funcionam enquanto o cursor estiver num campo de entrada.

> [!WARNING]
> **F9** e **F10** enviam para o mercado ordens de mercado reais sem confirmação.

## Conteúdo recomendado

[Área de trabalho](workspace.md)

[Componentes](components.md)
