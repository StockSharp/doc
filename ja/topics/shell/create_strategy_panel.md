# ストラテジーパネルの作成

[Shell](../shell.md) の各ストラテジーには、2 つのパネルがあります。[エミュレーション](user_interface/emulation.md) 領域の設定パネルと、[リアルタイム](user_interface/real_time.md) 領域の監視パネルです。既定では、どちらも共通のパネルで、パラメーターのテーブルと、エミュレーションの場合は履歴の設定タブがあります。独自のパネルが必要になるのは、ストラテジーにそれ以外にも表示するものがある場合です。

## ひな形

パネルは `Shell.Avalonia/Shell.Avalonia/Views/Strategies/` にあります。独自のパネルは、2 つの共通パネルのいずれかを内部で使う、通常の Avalonia の `UserControl` です。

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="マイストラテジー、テスト" />
</UserControl>
```

`TestingView` は設定パネル、`MonitoringView` は監視パネルです。`Header` プロパティは、パネルがタイトルバーに表示する自分の名前です。

パネルのデータコンテキストは、常に `StrategyDraftViewModel`、つまりユーザーが編集するモデルそのものです。これを通じて、ストラテジーの名前、パラメーター、実行の設定、現在の状態にアクセスできるため、独自の要素はメインウィンドウを介さずに、このモデルへ直接バインドします。

## パネルとストラテジーの関連付け

どのストラテジーにどのパネルを表示するかは、`StrategyDraftViewLocator` が決めます。そこには「領域 + テンプレートの種類 — パネル」の組み合わせが列挙されています。

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// 他のテンプレートの種類はここで処理します。
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

最後の 2 行が既定のパネルです。何も追加されていないストラテジーには、これらのパネルが割り当てられます。

## カウンタを自動で更新する

[ブレイクアウト戦略](create_strategy.md) 用に、一般的な `Backtest` の前に別々のオプションを追加してください。パネルがこのテンプレートでのシミュレーションにのみ使用されていることを確認するために、2つのモデルプロパティを検証してください。

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

グリッドの1行目には、`Name` と `Performance.Trades` にテキストブロックを配置します。2行目には `TestingView` を配置します。終了後、**約定数** カラムとカウントを比較します。計算中の更新は異なるタイミングで到達する可能性があります。通常のSMAの隣のギアをクリックします。パラメータの上に追加行はありません。戦略に戻り、その戦略のギアをクリックします。カウンターは、このインスタンスの結果を再び表示します。

![Range Breakout と SMA の個別の結果](../../images/shell-breakout-repeat.png)

[DesktopDriver](../mcp/desktop_driver.md) を使用して確認する場合、テキストブロックに `AutomationProperties.AutomationId="LessonTrades"` を割り当てます。`ui_find` でその要素を検索し、`ui_snapshot` の応答から `state.text.value` を読み取ります。その後、起動を停止した後、`ui_grid_rows` の必要な行の `TradesCount` と値を比較します。新しいインスタンスで起動前に設定された場合、値はゼロです。

## ローソク足と移動平均を表示

戦略クラスは `IShellStrategyChartSource` を実装できます。`PrepareChart` メソッドは Shell からチャートを受け取ります。同じエリアに `AddCandles()` でローソク足を、`AddIndicator(average)` で移動平均を追加します。

ローソク足ハンドラーでは、データを形成し、1回の呼び出しでチャートに送信します。ローソク足とインジケーターのポイントには同じ時間を使います。

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

起動時に、インジケーターの状態をリセットします。`ReleaseChart` では、要素およびチャートへの参照を解放します。例では、移動平均は表示用にのみ使用されています。例では、BTCUSDTの3月の履歴で15分間隔を使用し、SMA(20)の最初の値は61,310.105です。最初の20の終値を加算し、20で割ります。これはUTCの04:45で3月1日のローソク足に該当し、ローソク足が閉じた後、その値が確定します。

**同じインスタンス**を再起動してください。凡例には、1つのローソク足シリーズと1つの線が残るべきです。両方の計算で2,879本のローソク足、2,860の平均値、564の約定が生成されました。取引執行の確認により、各操作の時間、方向、価格、数量が一致することが確認されました。

![同じ領域に表示されたローソク足とオレンジ色の SMA 20](../../images/shell-custom-chart-00.png)

## 表示する必要がないもの

約定のチャート、統計、収益曲線、注文、自己約定を独自のパネルに描画する必要はありません。これらは隣にある別のパネルで、どのストラテジーについても自動的に内容が表示されます。

## 推奨コンテンツ

[ストラテジーの作成](create_strategy.md)
