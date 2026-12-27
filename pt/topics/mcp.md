# Ligação de agentes de IA (MCP)

O **MCP** (Model Context Protocol) é um protocolo aberto através do qual um agente de IA (Claude Code, Claude Desktop ou qualquer outro cliente MCP) chama as ferramentas de um programa externo, o servidor MCP. O próprio cliente inicia o servidor como processo filho e troca mensagens com ele através da entrada e da saída padrão. O servidor comunica que ferramentas tem, o que faz cada uma e que parâmetros aceita, e o agente decide que ferramenta chamar e recebe a resposta.

Com o [Studio.Mcp](mcp/studio_mcp.md), um agente de IA pode interagir com as aplicações StockSharp que já estão em execução. O cliente MCP inicia o servidor no mesmo computador e com a mesma conta de utilizador que a aplicação.

## Verificar a ligação

1. Abra a versão da aplicação para Avalonia e ligue o [Studio.Mcp](mcp/studio_mcp.md) ao cliente do agente.
2. Peça ao agente que execute `list_products`. Procure a sua aplicação na resposta e verifique os comandos disponíveis.
3. Experimente primeiro um comando de consulta. O estado da aplicação mantém-se inalterado.

| Aplicação | Comando | Resultado |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | Lista de ordens |
| [Hydra](hydra.md) | `hydra_list_sources` | Fontes de dados e respetivos estados |
| [Designer](designer.md) | `designer_list_strategies` | Estratégias e respetivos estados |
| [Shell](shell.md) | `shell_list_strategies` | Estratégias da área de trabalho «Emulação» |

Para utilizar o [controlo remoto](shell/remote_control.md) através do site ou do [Telegram](telegram_services/control_panel.md), inicie sessão com a sua conta StockSharp. Esta opção funciona sem um agente de IA.

## Ver também

[Comandos dos programas (Studio.Mcp)](mcp/studio_mcp.md)

[Desenvolvimento Assistido por IA](api/ai_development.md)
