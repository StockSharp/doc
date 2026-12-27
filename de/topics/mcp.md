# KI-Agenten anbinden (MCP)

**MCP** (Model Context Protocol) ist ein offenes Protokoll, über das ein KI-Agent (Claude Code, Claude Desktop oder ein beliebiger anderer MCP-Client) die Werkzeuge eines externen Programms aufruft — eines MCP-Servers. Der Client startet den Server selbst als Kindprozess und tauscht mit ihm Nachrichten über die Standardein- und -ausgabe aus. Der Server teilt mit, welche Werkzeuge er hat, was jedes davon tut und welche Parameter es annimmt, und der Agent entscheidet, welches Werkzeug er aufruft, und erhält die Antwort.

Über [Studio.Mcp](mcp/studio_mcp.md) kann ein KI-Agent bereits laufende StockSharp-Anwendungen steuern. Der MCP-Client startet den Server auf demselben Rechner und unter demselben Benutzerkonto wie die Anwendung.

## Verbindung prüfen

1. Öffnen Sie die Avalonia-Version der Anwendung und binden Sie [Studio.Mcp](mcp/studio_mcp.md) in den Client des Agenten ein.
2. Bitten Sie den Agenten, `list_products` aufzurufen. Suchen Sie in der Antwort nach Ihrer Anwendung und prüfen Sie die verfügbaren Befehle.
3. Probieren Sie zuerst einen Lesebefehl aus. Der Zustand der Anwendung bleibt dabei unverändert.

| Anwendung | Befehl | Ergebnis |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | Liste der Orders |
| [Hydra](hydra.md) | `hydra_list_sources` | Datenquellen und ihr Status |
| [Designer](designer.md) | `designer_list_strategies` | Strategien und ihr Status |
| [Shell](shell.md) | `shell_list_strategies` | Strategien im Arbeitsbereich „Emulation“ |

Für die [Fernsteuerung](shell/remote_control.md) über die Website oder über [Telegram](telegram_services/control_panel.md) benötigen Sie ein StockSharp-Konto. Die Fernsteuerung funktioniert ohne KI-Agenten.

## Siehe auch

[Programmbefehle (Studio.Mcp)](mcp/studio_mcp.md)

[KI-unterstützte Entwicklung](api/ai_development.md)
