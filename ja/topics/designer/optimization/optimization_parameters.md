# 最適化パラメーター

最適化は、次の型を持つストラテジーパラメーターに対して実行されます。

- 数値（整数および小数）
- 選択リストからインストルメンツおよびデータタイプを指定する
- 時間（[TimeSpan](xref:System.TimeSpan)）
- ブール値（真-偽）
- [Unit](../../api/strategies/unit_type.md) 値

既定では、これらの型を持つすべてのパラメーターが [オプティマイザーパラメーター表](brute_force.md) に表示されます。最適化からパラメーターを除外するには、次のようにします。

- [ダイアグラム](../strategies/using_visual_designer.md)の場合は対象のブロックを選択し、プロパティを開きます。**詳細設定** に切り替え、**パラメータ** のチェックを外します：

![Designer 最適化 01](../../../images/designer-optimization-01.png)

- [コード](../strategies/using_code.md)の場合は、パラメーターを定義するときにコードを書き、[CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize) プロパティを変更する必要があります。

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// 最適化対象からパラメーターを除外する
_long.CanOptimize = false;
```

利用可能な最適化パラメーターを変更した後、[最適化パネル](brute_force.md) を再度開きます。

## テストする値を定義する

必要なだけのラインを有効にします。期間については、**から**、**まで**、および**ステップ**を設定します。銘柄またはデータタイプについては、リストから値を選択します。数値の境界が一致する場合、パラメータは固定され、各実行に含まれる必要があります。

20から30までの範囲で4のステップを指定した場合、得られる値は20、24、28です。30は自動的に含まれません。ステップが0のとき、実行前に該当の行を修正してください。各行のオプション数を[バックテストの総数](brute_force.md)と照合してください。

![2本の移動平均の期間範囲と刻み幅](../../../images/designer-parameter-range.png)
