# コンポーネント

プログラムウィンドウと戦略ドキュメントにはそれぞれパネルがあります。たとえば、**ログ** パネル（**共通** タブ）はアプリケーションメッセージを表示し、**約定** パネル（**バックテスト** タブ）は選択された戦略に関連する情報を提供します。パネルを移動する前に、そのグループのヘッダーを確認してください。望むエッジに固定する方法については、[ワークスペース](workspace.md) を参照してください。

テスト中または取引中には、プロセスを完全に制御する必要が生じます。完全な制御と分析のために、[Designer](../../designer.md) には、**リボン** の **コンポーネント** グループで選択して追加できるグラフィカルコンポーネントが含まれています。

![Designer コンポーネント](../../../images/designer-components.png)

- [チャート](components/chart.md) - ローソク足チャートまたはインジケーター、あるいはその両方を表します。ストラテジー内に存在するすべての[チャートパネル](../strategies/using_visual_designer/elements/common/chart.md)キューブを含みます。
- [P/L](components/pnl_equity.md) - 損益（未実現）、損益（実現）、手数料のチャートを表します。
- [約定](components/trades.md) - 約定のテーブルを表し、ストラテジーのすべての約定に関する完全な情報を表示します。
- [注文](components/orders.md) - 注文のテーブルを表し、ストラテジーのすべての注文に関する完全な情報を表示します。
- [ポジション](components/positions.md) - ストラテジーの銘柄に対するポジションのテーブルを表します。
- [統計](components/statistics.md) - P/L、約定、ポジション、注文のカテゴリでグループ化されたテーブルを表します。ストラテジーのパフォーマンスに関するデータを含みます。
- [ティック約定](components/tick_trades.md) - 約定のテーブルを表し、選択した銘柄のすべての約定に関する完全な情報を表示します。
- [ポジションチャート](components/positions.md) - ポジションチャートを表します。
- プロパティ - [バックテスト設定](components/backtesting_settings.md) のテーブル、または [ライブ設定](components/live_settings.md) のテーブルを表します。
- [スキーマ](../strategies/using_visual_designer/diagram_panel.md) - スキーマデザイナーを表します。
- [ソースコード](../strategies/using_code.md) - ソースコードに基づくストラテジーを作成または編集するためのウィンドウを表します。
- [DLL](../strategies/using_dll/dll_panel.md) - DLL メタデータを表示するためのウィンドウです。既製の DLL に基づいてストラテジーを作成する場合に使用します。
- [オプションポジションチャート](../strategies/using_visual_designer/elements/options/chart_positions.md) - オプションポジションチャートを表します。
- [オプションボード](../strategies/using_visual_designer/elements/options/option_desk.md) - オプションテーブルを表します。
- [板情報](components/order_book.md) - 売買の指値注文のテーブルを表します。
- [注文ログ](../../terminal/user_interface/components/order_log.md) - 注文のテーブルを表し、選択した銘柄のすべての注文に関する完全な情報を表示します。
