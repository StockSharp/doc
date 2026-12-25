# プログラミング言語

[コードエディターとデバッガーの使い方](using_code/editor.md)では、履歴データでストラテジーをステップ実行して変数を調べる方法を紹介します。

[Designer](../../designer.md) は、取引ストラテジーを作成するために 3 つのプログラミング言語をサポートしています。

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md) 
- [Python](using_code/python.md)

C# と Python の豊富なストラテジーサンプルは、[AlgoTrading API フォルダー](https://github.com/StockSharp/AlgoTrading/tree/main/API) で入手できます。これらはすべて [Designer](../../designer.md) で動作します。

## C#

C# は、取引ストラテジーを開発するための主要な言語です。すべてのコンポーネント、例、およびコアコードは C# で記述されています。C# では、[S#](../../api.md) プラットフォームアーキテクチャ全体に完全にアクセスできます。

## F#

F# は Microsoft の関数型プログラミング言語です。F# の取引ストラテジーは、すべての API 機能に完全にアクセスでき、テストとライブ取引の両方に使用できます。

## Python 

Python 統合により、Python プログラミング言語を使用して取引ストラテジーを記述できるため、Python 開発者がプラットフォームで作業しやすくなります。

## 1本のローソク足ソースから複数のブロックを供給する

各言語で独自の要素を作成し、コンパイルし、ダイアグラム上の**ローソク足**出力に接続できます。タスクに応じて例を選んでください。

- [C#](using_code/csharp/creating_your_own_cube.md) — 2つの出力のいずれかに値をルートし、2つの時点での異なるしきい値をチェックする。
- [F#](using_code/fsharp/creating_your_own_cube.md) — 条件の満たされただけでローソク足の本体サイズを渡す。
- [Python](using_code/python/creating_your_own_cube.md) — 闭値を取得し、デバッガーで確認する。

開始する前に、入力タイプを確認してください。ローソク足の本体を計算するには、ブロックは両方の価格が必要ですので、完全なローソク足を接続してください。
