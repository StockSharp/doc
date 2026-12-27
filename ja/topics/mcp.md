# AI エージェントの接続（MCP）

**MCP**（Model Context Protocol）は、AI エージェント（Claude Code、Claude Desktop、またはその他の MCP クライアント）が外部プログラム、つまり MCP サーバーのツールを呼び出すためのオープンなプロトコルです。クライアントはサーバーを子プロセスとして自ら起動し、標準入力と標準出力を通じてメッセージをやり取りします。サーバーは、どのようなツールがあり、それぞれが何をし、どのパラメーターを受け取るかを通知し、エージェントはどのツールを呼び出すかを判断して応答を受け取ります。

AI エージェントは [Studio.Mcp](mcp/studio_mcp.md) を介して、起動済みの StockSharp アプリを操作できます。MCP クライアントは、アプリと同じコンピューター上で、同じユーザーアカウントを使ってサーバーを起動します。

## 接続の確認

1. 対象アプリの Avalonia 版を開き、エージェントのクライアントに [Studio.Mcp](mcp/studio_mcp.md) を接続します。
2. エージェントに `list_products` の実行を依頼します。応答から対象のアプリを探し、使用できるコマンドを確認します。
3. 最初は読み取り専用のコマンドを試してください。アプリの状態を変更せずに動作を確認できます。

| アプリ | コマンド | 取得できる情報 |
|---|---|
| [Terminal](terminal.md) | `terminal_list_orders` | 注文一覧 |
| [Hydra](hydra.md) | `hydra_list_sources` | データソースとその状態 |
| [Designer](designer.md) | `designer_list_strategies` | ストラテジーとその状態 |
| [Shell](shell.md) | `shell_list_strategies` | 「エミュレーション」ワークスペースのストラテジー |

ウェブサイトや [Telegram](telegram_services/control_panel.md) から[リモート管理](shell/remote_control.md)を利用するには、StockSharp アカウントでログインします。AI エージェントは不要です。

## 推奨コンテンツ

[プログラムのコマンド（Studio.Mcp）](mcp/studio_mcp.md)

[AI 支援開発](api/ai_development.md)
