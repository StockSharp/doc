# S# グラフィカルコンポーネントのテーマ

S# のグラフィカルコンポーネントはすべて、ライトとダークの 2 つのテーマで用意されています。テーマはアプリケーションのレベルで一度だけ指定し、それをすべてのコンポーネントが一斉に受け取ります。色は個々のコントロールに書かれているのではなく、リソースから取得されるためです。

ライトテーマ:

![API GUI テーマ 01](../../../images/api-gui-light-theme.png)

ダークテーマ:

![API GUI テーマ 02](../../../images/api-gui-dark-theme.png)

テーマを設定するには 1 行書くだけで十分です:

```cs
...
ThemeExtensions.ApplyDefaultTheme();
...
```

**[ThemeExtensions](xref:StockSharp.Xaml.ThemeExtensions) の主なメソッド**

- [ThemeExtensions.ApplyDefaultTheme](xref:StockSharp.Xaml.ThemeExtensions.ApplyDefaultTheme(System.Boolean)) \- ダークまたはライトのテーマを適用します。
- [ThemeExtensions.Invert](xref:StockSharp.Xaml.ThemeExtensions.Invert) \- テーマを反対のものに切り替えます。
- [ThemeExtensions.IsCurrDark](xref:StockSharp.Xaml.ThemeExtensions.IsCurrDark) \- 現在のテーマがダークかどうか。

テーマの変更は直ちに反映されます。アプリケーションを再起動する必要はなく、開いているパネルとチャートはすべて新しい色で描き直されます。

取引コンポーネントに固有の色 \- 上昇と下落、買いと売り、オーダーブックの各レベル、テーブルのグリッド線 \- は別のリソースのまとまりとして存在し、テーマとともに変化します。そのため、色を自分で決めるのではなくこのまとまりから取得する独自のコントロールは、どちらのテーマでも同じようになじんで見えます。

## Avalonia のカスタムパレット

`Application.Styles` に `StockSharpTheme.axaml` を追加します。`App.Initialize` で `AvaloniaXamlLoader.Load(this)` を呼び出した後、テーマごとに色を設定します。この例では `Avalonia.Media`、`Avalonia.Styling`、`StockSharp.Xaml` を使用します。

```cs
var palette = new StockSharpPalette(
    Window: Color.Parse("#121D1C"),
    Panel:  Color.Parse("#1F3934"),
    Header: Color.Parse("#32544F"),
    Text:   Color.Parse("#F0FAF8"),
    Border: Color.Parse("#4A6B64"),
    Accent: Color.Parse("#5FE4B8"));

palette.Apply(this, ThemeVariant.Dark);
```

`Panel` はチャート、チャートのツールバー、表の各行の背景色を指定します。`Header` は見出しの背景色、`Border` は枠線とグリッド線の色を指定します。ライトモードには別のパレットを `ThemeVariant.Light` に適用します。チャートに個別のテーマを指定した場合、その設定が維持されます。
