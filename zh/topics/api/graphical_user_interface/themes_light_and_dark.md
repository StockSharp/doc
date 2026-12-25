# S# 图形组件的主题

所有 S# 图形组件都有两种配色主题 \- 亮色和暗色。主题只在应用程序层面设置一次，所有组件会立即采用它：颜色取自资源，而不是在每个控件里单独写死。

亮色主题：

![API GUI 主题 01](../../../images/api-gui-light-theme.png)

暗色主题：

![API GUI 主题 02](../../../images/api-gui-dark-theme.png)

设置主题只需要一行代码：

```cs
...
ThemeExtensions.ApplyDefaultTheme();
...
```

**[ThemeExtensions](xref:StockSharp.Xaml.ThemeExtensions) 的主要方法**

- [ThemeExtensions.ApplyDefaultTheme](xref:StockSharp.Xaml.ThemeExtensions.ApplyDefaultTheme(System.Boolean)) \- 应用暗色或亮色主题。
- [ThemeExtensions.Invert](xref:StockSharp.Xaml.ThemeExtensions.Invert) \- 切换到相反的主题。
- [ThemeExtensions.IsCurrDark](xref:StockSharp.Xaml.ThemeExtensions.IsCurrDark) \- 当前主题是否为暗色。

主题的切换立即生效：不需要重启应用程序，所有已打开的面板和图表都会以新的颜色重绘。

交易组件特有的颜色 \- 上涨和下跌、买入和卖出、订单簿档位、表格网格 \- 存放在单独的一组资源中，并随主题一起变化。因此，凡是从这组资源取色而不是自己写死颜色的自定义控件，在两种主题下看起来都同样得体。

## 在 Avalonia 中自定义调色板

在 `Application.Styles` 中引入 `StockSharpTheme.axaml`。在 `App.Initialize` 中调用 `AvaloniaXamlLoader.Load(this)` 后，为各个主题设置颜色。示例使用 `Avalonia.Media`、`Avalonia.Styling` 和 `StockSharp.Xaml`。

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

`Panel` 设置图表、图表工具栏和表格行的背景色。`Header` 设置表头背景色，`Border` 设置边框和网格线的颜色。浅色模式可将另一套调色板应用于 `ThemeVariant.Light`。单独指定了主题的图表会保留该主题。
