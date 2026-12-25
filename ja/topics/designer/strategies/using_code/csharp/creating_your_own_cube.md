# 独自のキューブを作成する

[ダイアグラムからキューブ](../../using_visual_designer/composite_elements.md)を作成する場合と同様に、C# コードに基づいて独自のキューブを作成できます。このようなキューブは、ダイアグラムから作成したキューブよりも高機能になります。

コードからキューブを作成するには、**自分の要素** フォルダー内に作成する必要があります。

![Designer ソースコード要素 00](../../../../../images/designer-source-code-elem-00.png)

以下の例では、キューブは [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement) クラスを継承し、次のようになります。

```cs
/// <summary>
/// 入力ソケットと出力ソケットの使用方法を示すサンプルダイアグラム要素です。
///
/// https://doc.stocksharp.com/topics/Designer_Combine_Source_code_and_standard_elements.html
/// </summary>
public class EmptyDiagramElement : DiagramExternalElement
{
	private readonly DiagramElementParam<int> _minValue;

	public EmptyDiagramElement()
	{
		// パラメーターの作成方法を示すプロパティの例です。

		_minValue = AddParam("MinValue", 10)
			.SetBasic(true) // パラメーターを basic モードで表示します。
			.SetDisplay("パラメーター", "最小値", "最小値パラメーターの説明", 10);
	}

	// 出力ソケットは DiagramExternal 属性でマークされたイベントです。

	[DiagramExternal]
	public event Action<Unit> Output1;

	[DiagramExternal]
	public event Action<Unit> Output2;

	// 入力ソケットは DiagramExternal 属性でマークされたメソッドパラメーターです。

	// 新しい引数を受信するたびに Process メソッドを呼び出すにはコメント解除します。
	// (すべての入力引数を受信するまで待つ必要はありません)
	//public override bool WaitAllInput => false;

	[DiagramExternal]
	public void Process(CandleMessage candle, Unit diff)
	{
		var res = candle.ClosePrice + diff;

		if (diff >= _minValue.Value)
			Output1?.Invoke(res);
		else
			Output2?.Invoke(res);
	}

	public override void Start()
	{
		base.Start();

		// 開始前のロジックを追加します。
	}

	public override void Stop()
	{
		base.Stop();

		// 停止後のロジックを追加します。
	}

	public override void Reset()
	{
		base.Reset();

		// 内部状態をリセットするロジックを追加します。
	}
}
```

このコードでは、キューブに 2 つの入力ソケットと 2 つの出力ソケットがあります。入力ソケットは、メソッドに [DiagramExternalAttribute](xref:StockSharp.Diagram.DiagramExternalAttribute) 属性を適用することで定義されます。

```cs
[DiagramExternal]
public void Process(CandleMessage candle, Unit diff)
```

出力ソケットは、イベントに属性を適用することで定義されます。キューブの例では、このようなイベントが 2 つあります。


```cs
[DiagramExternal]
public event Action<Unit> Output1;

[DiagramExternal]
public event Action<Unit> Output2;
```

したがって、出力ソケットも 2 つになります。

さらに、キューブのプロパティを作成する方法を示しています。

```cs
_minValue = AddParam("MinValue", 10)
	.SetBasic(true) // パラメーターを basic モードで表示します。
	.SetDisplay("パラメーター", "最小値", "最小値パラメーターの説明", 10);
```

[DiagramElementParam](xref:StockSharp.Diagram.DiagramElementParam`1) クラスを使用すると、設定を保存および復元する方法が自動的に利用されます。

**最小値** プロパティは基本プロパティとしてマークされており、[基本プロパティ](../../using_visual_designer/diagram_panel.md) モードで表示されます。

コメントアウトされている [WaitAllInput](xref:StockSharp.Diagram.DiagramExternalElement.WaitAllInput) プロパティは、入力ソケットを持つメソッド呼び出しのタイミングを担います。

```cs
//public override bool WaitAllInput => false;
```

コメント解除すると、少なくとも 1 つの値が到着した時点で、**プロセス** メソッドが常に呼び出されます (この例では、ローソク足または数値のいずれかです)。

作成されたキューブをダイアグラムに追加するには、パレットの **自分の要素** セクションで作成したキューブを選択する必要があります。

![Designer ソースコード要素 01](../../../../../images/designer-source-code-elem-01.png)

> [!WARNING]
> C# コードのキューブは、C# コードで作成されたストラテジーでは使用できません。[キューブから](../../using_visual_designer.md)作成されたストラテジーでのみ使用できます。

## ブロックの両方の出力をテストする

例のコピーを作成し、`Split` と名前を付けてください。各インスタンスに `Limit` パラメータを追加します。ローソク足を入力として受け取ります。終値と始値の絶対値の差を計算します。その結果が閾値以上の場合、最初の出力に通過させ、それ以外の場合、二番目の出力に通過させます。

1. ブロックをコンパイルする。**自分の要素**からこのブロックをダイアグラムに2回移動する。両方の入力を5分間ローソク足の1つのソースに接続する。
2. 上側のブロックのしきい値を 0.20、下側を 0.30 にします。上側の最初の出力と下側の二番目の出力にブレークポイントを設定します。両方のブレークポイントで最小値と最大値を 0.20 に設定します。
3. バックテストを実行します。例では、Sberbankの株式と2021年12月2日の1分間の歴史データを使用しています。ローソク足の本体サイズが0.20に達すると、上部のブロックがトリガーされます。**続ける**をクリックします。同じローソク足において、2番目のブロックの下部出力でストップが発生します。

![同じローソク足を受け取る2つの Split としきい値 0.30 の第2出力での停止](../../../../../images/designer-split-two-limits.png)

下側のブロックのしきい値を 0.20 に変更して再テストします。値が等しいと最初の出力が作動します。この値ではデバッガーは二番目の出力で停止しなくなります。

## 関連項目

[インジケーターの作成](create_own_indicator.md)
