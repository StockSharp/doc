# Visual Studio および Visual Studio Code で DLL をデバッグする

Visual Studio には、Visual Studio デバッガーを使用して実行中のプロセスへアタッチする仕組みがあります。Visual Studio デバッガーについては、ドキュメント [実行中のプロセスにアタッチ](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022) で詳しく説明されています。デバッグプロセスは、[DLL の使用](../using_dll.md)セクションで追加したストラテジーを例に示します。

1. プロセスにアタッチして DLL ストラテジーのデバッグを開始するには、DLL がメモリに読み込まれている必要があります。DLL は[ストラテジーを追加](../using_dll.md)した後にメモリへ読み込まれます。DLL がメモリに読み込まれたら、プロセスにアタッチできます。

![Designer DLL 戦略の作成 01](../../../../images/designer-creation-strategy-dll-01.png)

2. Visual Studio で **デバッグ -> プロセスにアタッチ** を選択します。

![Designer Visual Studio を使用した DLL キューブのデバッグ 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. **プロセスにアタッチ** ダイアログボックスで、アタッチしたい **Designer.exe** プロセスを **利用可能なプロセス** リストから探します。

![Designer Visual Studio を使用した DLL キューブのデバッグ 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

プロセスが別のユーザーアカウントで実行されている場合は、**すべてのユーザーのプロセスを表示** チェックボックスをオンにする必要があります。

4. **アタッチ先** ウィンドウで、デバッグする必要があるコードタイプが指定されていることが重要です。既定の **自動** パラメーターはデバッグ対象のコードタイプを判定しようとしますが、常に正しく識別できるとは限りません。コードタイプを手動で設定するには、次の手順を実行する必要があります。

- **アタッチ先** フィールドで **選択** をクリックします。
- **コードタイプを選択** ダイアログボックスで **これらのコードタイプをデバッグ** ボタンをクリックし、デバッグ対象の型を選択します。
- OK をクリックします。

![Designer Visual Studio を使用した DLL キューブのデバッグ 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. **アタッチ** ボタンをクリックします。

6. Visual Studio でコードにブレークポイントを設定します。ブレークポイントが赤く、赤で塗りつぶされている場合 ![Designer Visual Studio を使用した DLL キューブのデバッグ 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png)（かつ Studio がデバッグモードの場合）、正確なバージョンの DLL が読み込まれたことを意味します。ブレークポイントが赤く、白で塗りつぶされている場合 ![Designer Visual Studio を使用した DLL キューブのデバッグ 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png)（かつ Studio がデバッグモードの場合）、誤ったバージョンの DLL が読み込まれたことを意味します。

7. この例では、ブレークポイントは **public void ProcessCandle(Candle candle)** メソッドの最初の行に設定されています。ストラテジーが [Designer](../../../designer.md) で実行され、ローソク足の値が DLL に渡され始めるとすぐに、Visual Studio はブレークポイントで停止します。そこから、コードの実行を追跡できます。

![Designer Visual Studio を使用した DLL キューブのデバッグ 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING]
> デバッガー下でコードが停止している間、**Designer** プログラム内のすべてのプロセスは一時停止します。プログラムが実取引に接続されている場合、デバッガーで長時間停止すると切断が発生します。

## Visual Studio Codeからアタッチ

デバッグシンボルを含めてライブラリをビルドします。同じビルドのソースを開き、対応する `.pdb` ファイルを DLL と同じフォルダーに置きます。Designer で[ライブラリから戦略を読み込みます](../using_dll.md)。エディターでマネージドデバッガーのアタッチ構成を選び、起動中の Designer のプロセス ID を指定します。

1. 板情報ハンドラー内の実行行にブレークポイントを設定し、プロセスに接続します。デバッガーがシンボルを読み込んでいることを確認します。
2. ローソク足のバックテストを実行します。一時停止時に `book.Bids[0]` と `book.Asks[0]` を確認してください。最初のスクリーンショット例では、価格は 305.23 と 305.25 です。
3. **F10** を押してラインを越え、**F5** を押して次のスナップショットを比較してください。ブレークポイントを削除して実行を再開した後、離脱してください。

この `netcoredbg` の Windows 環境での設定において、デバッガーエクスイクティブへのパス名にはラテン文字および数字のみを使用してください。ブレークポイントが無効のままの場合、まずプロセス、DLL パスおよびシンボルファイルの一致を確認してください。

![ブレークポイントでの最良買い気配値と最良売り気配値](../../../../images/designer-debugger-depth.png)

## 関連項目

[ストラテジーのエクスポート](../../export_import/export.md)
