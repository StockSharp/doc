# 连接 AI 代理 (MCP)

**MCP**（Model Context Protocol）是一种开放协议，AI 代理（Claude Code、Claude Desktop 或任何其他 MCP 客户端）通过它调用外部程序（即 MCP 服务器）的工具。客户端自行将服务器作为子进程启动，并通过标准输入和输出与其交换消息。服务器会说明它提供哪些工具、每个工具的作用以及接受哪些参数，代理则决定调用哪个工具并接收响应。

AI 代理可以通过 [Studio.Mcp](mcp/studio_mcp.md) 操作已启动的 StockSharp 应用程序。MCP 客户端在运行应用程序的计算机上使用同一用户账户启动服务器。

## 检查连接

1. 打开相应应用程序的 Avalonia 版本，在代理客户端中连接 [Studio.Mcp](mcp/studio_mcp.md)。
2. 让代理调用 `list_products`，在返回结果中找到相应的应用程序并查看可用命令。
3. 首次检查时，请先试用只读命令。这样可以保持应用程序的当前状态。

| 应用程序 | 命令 | 返回内容 |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | 订单列表 |
| [Hydra](hydra.md) | `hydra_list_sources` | 数据源及其状态 |
| [Designer](designer.md) | `designer_list_strategies` | 策略及其状态 |
| [Shell](shell.md) | `shell_list_strategies` | “仿真”工作区中的策略 |

如需通过网站或 [Telegram](telegram_services/control_panel.md) 使用[远程控制](shell/remote_control.md)，请登录 StockSharp 账户。此功能无需连接 AI 代理。

## 另请参阅

[程序命令 (Studio.Mcp)](mcp/studio_mcp.md)

[AI 辅助开发](api/ai_development.md)
