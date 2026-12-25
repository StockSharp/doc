# DLL の使用

## アセンブリのインストールおよび更新方法

**共通 → インポート → ストラテジー**で **DLL** を選択し、ファイルを指定し、リストから特定の戦略タイプを選択します。パスと変更時間の確認を行います。互換性のあるバージョンのライブラリを追加します。元の場所を知っているアセンブリのみを読み込みます。

実行を停止し、同じパスにDLLを置き換えてください。`DepthLab`の例では、再構築によりソース名が`Book A`から`Book B`に変わります。Designerを再起動する前に後で同じ板情報スナップショットを使って結果を確認してください。編集可能なコピーを残す場合は、[エクスポート](../export_import/export.md)時にダイアグラムまたはソースコードを保存してください。

![戦略ライブラリのパス、バージョン、選択した型](../../../images/designer-dll-metadata.png)

既製の DLL を使用する方法は、**Visual Studio** や **JetBrains Rider** 環境で継続的に作業したいユーザーにとってなじみのある方法です。この方法には、**Designer** 内で[コード](using_code.md)を書く方法に比べて、いくつかの利点があります。

- **Designer** 内の組み込みエディターと比較して、より強力なコードエディターを使用できます。
- コードを再コンパイルすると、**Designer** 内のコンテンツが自動的に更新されます。
- コードを複数のファイルに分割できます（[コード](using_code.md)方式の場合、OneFile-OneStrategy バリアントのみが可能です）。
- [デバッガー](using_dll/debug_dll_in_visual_studio.md)を使用できます。

### Visual Studio でプロジェクトを作成

1. **Visual Studio** でストラテジーを作成するには、プロジェクトを作成する必要があります。

![Designer Visual Studio での DLL キューブ作成 00](../../../images/designer-creating-dll-element-in-visual-studio-00.png)

2. 次に、ストラテジーコードを書く必要があります。すぐに始めるには、[コードからのストラテジー](using_code/csharp/first_strategy.md)でテンプレートとして作成される SmaStrategy コードをコピーできます。

![Designer Visual Studio での DLL キューブ作成 03](../../../images/designer-creating-dll-element-in-visual-studio-03.png)

3. コードをコンパイルするには、NuGet パッケージ [StockSharp.Algo](https://www.nuget.org/packages/stocksharp.algo) を含めます。これには、すべてのストラテジーの基底クラス [Strategy](xref:StockSharp.Algo.Strategies.Strategy) が含まれています。

![Designer Visual Studio での DLL キューブ作成 04](../../../images/designer-creating-dll-element-in-visual-studio-04.png)

ストラテジーがチャート関連インターフェイスを使用する場合は、NuGet パッケージ [StockSharp.Charting.Interfaces](https://www.nuget.org/packages/stockSharp.charting.interfaces) を含めます。これらのインターフェイスには実際のチャートロジックは含まれておらず、コードをコンパイルするためだけに必要です。ストラテジーが **Designer** で実行されると、実際のチャート描画はこれらのインターフェイスを通じて行われます。

4. ストラテジーを作成した後、**ビルド** タブの **ソリューションをビルド** を押してプロジェクトをビルドする必要があります。

![Designer Visual Studio での DLL キューブ作成 01](../../../images/designer-creating-dll-element-in-visual-studio-01.png)

5. Visual Studio では既定で、プロジェクトは `…\bin\Debug\net10.0` フォルダーにビルドされます。

![Designer Visual Studio での DLL キューブ作成 02](../../../images/designer-creating-dll-element-in-visual-studio-02.png)

### DLL を Designer に追加

1. DLL からストラテジーを追加する操作は、[コード](using_code.md)からストラテジーを作成する操作と似ています。ただし、コンテンツタイプの定義段階で **DLL** を選択する必要があります。

![Designer DLL 戦略の作成 00](../../../images/designer-creation-strategy-dll-00.png)

2. ウィンドウで、アセンブリへのパス（.NET 10 と互換性がある必要があります）を指定し、型を選択する必要があります。後者が必要なのは、1 つの DLL に複数のストラテジー（または[インジケーター付きキューブ](using_dll/create_element_and_indicator.md)）を含められるためです。**確定** をクリックすると、ストラテジーが **スキーマ** パネルに追加され、使用できる状態になります。

![Designer DLL 戦略の作成 01](../../../images/designer-creation-strategy-dll-01.png)

3. [バックテスト](../backtesting/user_interface.md)、[ライブ](../live_execution/getting_started.md)でのストラテジー起動、およびその他の操作は、ダイアグラムやコードから作成したストラテジーと同様に動作します。

![Designer DLL 戦略の作成 02](../../../images/designer-creation-strategy-dll-02.png)
