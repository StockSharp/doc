# Conexión de agentes de IA (MCP)

**MCP** (Model Context Protocol) es un protocolo abierto mediante el cual un agente de IA (Claude Code, Claude Desktop o cualquier otro cliente MCP) llama a las herramientas de un programa externo, el servidor MCP. El propio cliente inicia el servidor como proceso hijo e intercambia mensajes con él a través de la entrada y la salida estándar. El servidor comunica qué herramientas tiene, qué hace cada una y qué parámetros acepta, y el agente decide qué herramienta llamar y recibe la respuesta.

Con [Studio.Mcp](mcp/studio_mcp.md), un agente de IA puede interactuar con las aplicaciones de StockSharp que ya están abiertas. El cliente MCP inicia el servidor en el mismo equipo y con la misma cuenta de usuario que la aplicación.

## Comprobar la conexión

1. Abra la versión de la aplicación para Avalonia y conecte [Studio.Mcp](mcp/studio_mcp.md) al cliente del agente.
2. Pida al agente que ejecute `list_products`. Busque su aplicación en la respuesta y compruebe qué comandos admite.
3. Pruebe primero un comando de consulta. Así se conserva el estado de la aplicación.

| Aplicación | Comando | Resultado |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | Lista de órdenes |
| [Hydra](hydra.md) | `hydra_list_sources` | Fuentes de datos y su estado |
| [Designer](designer.md) | `designer_list_strategies` | Estrategias y su estado |
| [Shell](shell.md) | `shell_list_strategies` | Estrategias del espacio de trabajo «Emulación» |

Para usar el [control remoto](shell/remote_control.md) desde el sitio web o por [Telegram](telegram_services/control_panel.md), inicie sesión con su cuenta de StockSharp. Esta opción funciona sin un agente de IA.

## Véase también

[Comandos de los programas (Studio.Mcp)](mcp/studio_mcp.md)

[Desarrollo asistido por IA](api/ai_development.md)
