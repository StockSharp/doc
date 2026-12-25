# ストラテジーの作成

## Shell で戦略を書く

この節はエディターを内蔵したバージョンが対象です。**テンプレート** に SMA、SMA Index と 2 種類の Stairs 戦略しか表示されない場合は、[ソースコードにクラスを追加](#shell-strategy-source)してください。そのバージョンでは **作成** でテンプレートの説明を追加します。

**エミュレーション** を開き、**+** をクリックして C#、F#、Python のいずれかのテンプレートを選びます。戦略設定の **コード** でテンプレートを編集し、履歴データのある銘柄を選びます。

![シミュレーターのコードタブに表示された戦略のソース](../../images/shell-code-editor.png)

最初のチェックのために、**C#** を選択し、銘柄と履歴を設定します。その後、**コード** を開き、**F5** を押します。もし停止せず、コンパイラーメッセージが表示された場合、行番号とカーソル位置を確認してください。たとえば、コンパイラがセミコロンを期待している場合、前の式の末尾をチェックします。テキストを修正し、再実行してください。戦略がローソク足を受け取れるようにするため、ハンドラ内のブレークポイントを設定してください。

### ローソク足ごとに条件を確認する

1. C# テンプレートの `OnCandle` を開き、`LogInfo` の行にカーソルを置いて **F9** を押します。この行では `close` と `size` にすでに値が入っています。
2. エディター内をクリックして **F5** を押します。実行が停止したらローカル変数を確認します。`candle` を展開すると各フィールドが表示されます。黄色の行は次に実行する文です。

![ローソク足をログに記録する直前のローカル変数](../../images/shell-debug-locals-00.png)

`close` を選択して **Ctrl+Alt+Q** を押します。ウォッチに次の式も追加し、各式を **Enter** で確定します。

- `close > candle.OpenPrice` は終値が始値を上回ったかどうかを示します。
- `close * size` は終値に注文数量を掛けた値です。

もう一度 **F5** を押します。次の停止時にデバッガーが式を再評価し、変化した値を強調表示します。例では終値が 61,287.40 から 61,792.20 に変わりました。

![次のローソク足で変化した価格と式の値](../../images/shell-debug-watch-00.png)

ウォッチの行を選んで **F2** を押すと式を編集できます。例えば `candle` を `candle.ClosePrice` に変更し、**Enter** で確定します。**→** と **←** でオブジェクトのフィールドやコレクションの要素を展開、折りたたみできます。

陽線だけで停止するには、ブレークポイントの行で **Shift+F9** を押し、`close > candle.OpenPrice` と入力します。**F5** で続行します。`close` を参照できるように、代入より後の行にブレークポイントを設定してください。

![ブレークポイントの条件と2つのウォッチ式](../../images/shell-editor-condition.png)

2024年3月1日のBTCUSDTにおける15分間ローソク足の例で、2番目の停止後、条件を設定します。UTC 00:15のローソク足は61,792.20で閉じました。次に3本のローソク足は始値より下に閉じました。**F5**を押してこれらをスキップし、UTC 01:15のローソク足（61,580.00で閉じた）まで進みます。デバッガーが常に停止する場合は、条件式を確認し、**適用**をクリックしてください。

**F10** で呼び出しをまとめて実行し、**F11** で呼び出し先に入り、**Shift+F11** で呼び出し元に戻ります。**Shift+F5** でデバッグを終了します。[エミュレーション結果](user_interface/emulation.md) で約定を確認できます。

[Designer で移動平均線のシグナルを確認する](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## Shell のソースコードに戦略を追加する

[Shell](../shell.md) に含まれるストラテジーは `Shell.Avalonia/Shell.Core/Strategies/` にあります。独自のストラテジーも同じ場所に追加し、3 つの手順を踏みます。ストラテジークラス、カタログへの登録、そして必要に応じて独自のパネルです。

## ストラテジークラス

ストラテジーは、StockSharp の `Strategy` を継承した通常のクラスです。Shell 固有のものは何もありません。

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "マイストラテジー";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// 標準のパラメーターと同じグループに入るように、グループはリソースから取得します。
			.SetDisplay("長さ", "移動平均の長さ", LocalizedStrings.Parameters)
			.SetOptimize(10, 50, 5);
	}

	public int Length
	{
		get => _length.Value;
		set => _length.Value = value;
	}

	protected override void OnStarted2(DateTime time)
	{
		base.OnStarted2(time);

		// データのサブスクリプションと取引ロジック
	}
}
```

エントリポイントは `OnStarted` ではなく `OnStarted2(DateTime)` です。これが呼び出される時点で、ストラテジーはすでに銘柄、ポートフォリオ、接続を受け取っているため、ここで直接データをサブスクライブできます。

`SetOptimize(...)` を指定して `Param(...)` で宣言したパラメーターは、[最適化](user_interface/optimization.md) タブに自動的に表示されます。総当たりするパラメーターの一覧とその範囲は、別途指定するのではなく、ストラテジー自体から読み取られます。

## ストラテジーカタログ

ストラテジーを選択ウィンドウに表示するには、2 か所に追加する必要があります。

1 つ目は、型の識別子からインスタンスを作成する `BuiltInStrategies` のファクトリです。

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

説明を追加する先は `_all` リストです。このリストを持つ `BuiltInStrategyTemplates` クラスに定数 `MyTypeId` を宣言し、ファクトリから `BuiltInStrategyTemplates.MyTypeId` として参照します。

```cs
new StrategyTemplateDefinition(MyTypeId, "マイストラテジー", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "長さ", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` は銘柄、ポートフォリオ、数量、およびローソク足シリーズを返します。それぞれの追加パラメータについては、キー、ラベル、タイプ、初期値、必須フラグ、最小値、最大値を指定します。

一般的な用途では、`StrategyTemplateKinds.Generic` が適しています。組み込みの戦略には `Sma`、`SmaIndex`、`StairsTrend`、`StairsCountertrend` といった値があります。Designer からインポートされたダイアグラムは `Designer` の形式になります。

**パラメータ**タブでユーザーが設定する値は、`StrategyMaterializer` に適用されます。その中で、新たなパラメータの解析も追加されています。

ストラテジーの設定はシェルによって保存・復元されるため、保存用のコードを別途書く必要はありません。

### 範囲突破をテストする

サンプル `RangeBreakoutStrategy` において、閉じたローソク足の終値は、**前の**ローソク足の境界と比較されます。まず、前の境界をローカル変数に保存します。その後、現在のローソク足の値で最大値と最小値のフィールドを更新します。最初の観測は境界を設定するだけです。

テンプレートカタログにおいて、例の識別子は `RangeBreakout` で、名前は **Range Breakout** です。`StrategyMaterializer.ApplyBuiltInParameters` において、`Series` プロパティに `GetSeries(draft)` を割り当てます。これにより、インターフェース内で別のシリーズを変更しても、戦略のサブスクリプションに影響を与えないようになります。

![戦略テンプレート一覧の Range Breakout](../../images/shell-breakout-00.png)

再構築後、**エミュレーション** で新しい行を選択してください。2024年3月に15分間単位の `BTCUSDT@BNBFT` ローソク足についてのテストでは564取引が生成されました。結果の検証として、最初の購入注文と次の売却注文の時刻、価格、数量を比較してください。

## 独自のパネル

標準のパラメーターパネルで十分な場合は、何もする必要はありません。Shell が自動的に表示します。独自のパネルが必要になるのは、ストラテジーにパラメーター以外にも表示するものがある場合です。その設定方法と監視方法は、[ストラテジーパネルの作成](create_strategy_panel.md) セクションで説明しています。

## 推奨コンテンツ

[ストラテジーパネルの作成](create_strategy_panel.md)

[Designer からストラテジーを実行](run_strategies_from_designer.md)
