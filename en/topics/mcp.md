# Connecting AI agents (MCP)

**MCP** (Model Context Protocol) is an open protocol by which an AI agent (Claude Code, Claude Desktop or any other MCP client) calls the tools of an external program — an MCP server. The client starts the server itself as a child process and exchanges messages with it through the standard input and output. The server reports which tools it has, what each of them does and which parameters it accepts, and the agent decides which tool to call and receives the answer.

An AI agent can use [Studio.Mcp](mcp/studio_mcp.md) to work with StockSharp applications that are already running. The MCP client starts the server on the same computer and under the same user account as the application.

## Check the connection

1. Open the Avalonia version of the application and connect [Studio.Mcp](mcp/studio_mcp.md) to your agent’s client.
2. Ask the agent to call `list_products`. Find your application in the response and check which commands it offers.
3. Try a read-only command first. It leaves the application state unchanged.

| Application | Command | Result |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | Orders |
| [Hydra](hydra.md) | `hydra_list_sources` | Data sources and their status |
| [Designer](designer.md) | `designer_list_strategies` | Strategies and their status |
| [Shell](shell.md) | `shell_list_strategies` | Strategies in the Emulation workspace |

To use [remote control](shell/remote_control.md) from the website or via [Telegram](telegram_services/control_panel.md), sign in with your StockSharp account. This option works without an AI agent.

## See also

[Program commands (Studio.Mcp)](mcp/studio_mcp.md)

[AI-Assisted Development](api/ai_development.md)
