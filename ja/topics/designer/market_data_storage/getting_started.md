# はじめに

## 2つのデータストアを確認する

**マーケットデータ**でローカルストレージを追加し、ルートフォルダを選択します。チェックを行い、記録を保存し、形式を指定し、カレンダーで日付を選びます。2番目のフォルダについても同様の手順を繰り返します。切り替えを行う際は、設定でパスを確認してください。

取引所、間隔、最初のローソク足および最後のローソク足を比較し、すべての一致する時刻における価格とボリュームを比較する。フォルダの変更後に空のカレンダーが表示される場合、異なる形式またはネストレベルが選択された可能性がある。

![保存前のローカルストレージ設定](../../../images/designer-storage-check.png)

履歴データストレージを作成するには、**市場データ** タブの ![Designer 履歴データリポジトリの作成 00](../../../images/designer-creating-repository-of-historical-data-00.png) ボタンをクリックします。現在のストレージパラメーターを変更するには、![Designer 履歴データリポジトリの作成 01](../../../images/designer-creating-repository-of-historical-data-01.png) をクリックします。現在のストレージをストレージ一覧から削除するには、![Designer 履歴データリポジトリの作成 02](../../../images/designer-creating-repository-of-historical-data-02.png) をクリックします。

![Designer 履歴データリポジトリの作成 03](../../../images/designer-creating-repository-of-historical-data-03.png)

履歴データストレージは、ローカルまたはリモートにできます。

ローカルストレージ - すべてのデータがローカルコンピューターに保存される場合です。ローカルストレージを設定するには、保存データが入っているフォルダーへのパスを設定するだけで十分です。

リモートストレージは別のコンピューター上に配置できます。設定するには、リモートストレージのアドレスを指定し、必要に応じてログインとパスワードを指定します。

マーケットデータ（銘柄、ローソク足、ティック取引、板情報など）をさまざまなソースから自動的に読み込み、ローカルストレージに保存するために設計された [Hydra](../../hydra.md) ソフトウェア（コード名 Hydra）を使用して、リモートストレージをローカルマシン上で再現できます。そのためには、[Hydra](../../hydra.md) をサーバーモードに切り替えます。

![Designer 履歴データリポジトリの作成 04](../../../images/designer-creating-repository-of-historical-data-04.png)

その後、[Designer](../../designer.md) で ![Designer 履歴データリポジトリの作成 00](../../../images/designer-creating-repository-of-historical-data-00.png) ボタンをクリックして新しいストレージを作成します。ストレージ設定のアドレス欄に "net.tcp:\/\/localhost:8000" を指定します。OK をクリックします。[Hydra](../../hydra.md) をリモートストレージとして使用する場合は、[Hydra](../../hydra.md) が起動され、適切に設定されている必要があることを忘れないでください。

![Designer 履歴データリポジトリの作成 05](../../../images/designer-creating-repository-of-historical-data-05.png)

新しいストレージを追加した後、**ストレージ** ドロップダウンリストで選択できます。

![Designer 履歴データリポジトリの作成 06](../../../images/designer-creating-repository-of-historical-data-06.png)

また、ストレージファイルの形式（BIN または CSV）も選択する必要があります。データは 2 つの形式で保存できます。最大の圧縮率を提供する専用のバイナリ BIN 形式、または他のプログラムでデータを分析する際に便利なテキスト形式 CSV です。ディスク容量を節約する必要がある場合は BIN 形式が推奨されます。データを手動で調整する必要がある場合は CSV 形式が推奨されます。CSV は標準のメモ帳、MS Excel などで簡単に編集できます。

## 推奨コンテンツ

[銘柄のダウンロード](download_instruments.md)
