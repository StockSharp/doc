# キューブとインジケーターの作成

DLL アセンブリからキューブまたはインジケーターを作成するアルゴリズムは、コンテンツ選択段階を除き、コードから作成するプロセス（[キューブ](../using_code/csharp/creating_your_own_cube.md)と[インジケーター](../using_code/csharp/create_own_indicator.md)の作成を参照）と同様です。同様に、[DLL からストラテジー](../using_dll.md)を追加する場合、接続された DLL 内に作成されていれば、キューブタイプとインジケータータイプの両方を選択できます。

![キューブとインジケーターの作成 00 (1)](../../../../images/designer-import-element-00.png)

インジケーターの例では、アセンブリ `StockSharp.Algo.Indicators.dll` を追加してください。インジケーターのベースクラスは [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator) です。

![キューブとインジケーターの作成 00 (2)](../../../../images/designer-import-indicator-00.png)

キューブを作成する場合は、コードをコンパイルするために NuGet パッケージ [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) を含めます。これには、すべてのキューブの基底クラス [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement) が含まれています。

接続されたキューブまたはインジケーターをダイアグラムに追加する場合は、[キューブ](../using_code/csharp/creating_your_own_cube.md)または[インジケーター](../using_code/csharp/create_own_indicator.md)のセクションで説明されている手順に従う必要があります。

## 1つのアセンブリで2つのタイプ

サンプルライブラリ `ChartTools.dll` には、カスタム要素 `CandleSplit` とインジケーター `CloseSpan` が含まれています。**カスタム要素**を追加する場合、最初のタイプを選択してください。**インジケーター**を追加する場合、同じ DLL を指定し、2番目のタイプを選択してください。リストは、追加している項目に適したタイプを表示しています。

パレットで、保存された設定名で要素を検索します。たとえば `ChartTools`。**インジケーター** ブロック内において、**タイプ** の下に `CloseSpan` プロパティを見つけます。両方のシナリオに同じローソク足を適用します。チュートリアルでは、3番目のローソク足の本体が 0.02 です。しきい値が 0.2 の場合、小さな値に対するブランチがトリガーされ、しきい値が 0.02 の場合、大きな値に対するブランチがトリガーされます。いずれの場合も、3つの終値の範囲は 0.10 です。

![スキーマの設定に表示された自作ライブラリブロックのしきい値](../../../../images/designer-library-block.png)

## 関連項目

[Visual Studio で DLL キューブをデバッグ](debug_dll_in_visual_studio.md)
