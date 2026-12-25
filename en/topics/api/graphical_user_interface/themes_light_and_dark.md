# Themes of S# graphic components

All S# graphic components come in two themes \- the light one and the dark one. The theme is set once, at the application level, and all the components pick it up at once: the colors are taken from resources rather than written into every control.

The light theme:

![API GUI Thems 01](../../../images/api-gui-light-theme.png)

The dark theme:

![API GUI Thems 02](../../../images/api-gui-dark-theme.png)

One line is enough to set the theme:

```cs
...
ThemeExtensions.ApplyDefaultTheme();
...
```

**Main methods of [ThemeExtensions](xref:StockSharp.Xaml.ThemeExtensions)**

- [ThemeExtensions.ApplyDefaultTheme](xref:StockSharp.Xaml.ThemeExtensions.ApplyDefaultTheme(System.Boolean)) \- applies the dark or the light theme.
- [ThemeExtensions.Invert](xref:StockSharp.Xaml.ThemeExtensions.Invert) \- switches the theme to the opposite one.
- [ThemeExtensions.IsCurrDark](xref:StockSharp.Xaml.ThemeExtensions.IsCurrDark) \- whether the current theme is dark or not.

Changing the theme takes effect immediately: the application does not need to be restarted, all the open panels and charts are redrawn in the new colors.

The colors specific to the trading components \- rise and fall, buy and sell, order book levels, the grid lines of the tables \- live in a separate set of resources and change together with the theme. That is why your own control that takes its colors from that set instead of setting them itself will look equally at home in both themes.

## Custom palettes in Avalonia

Include `StockSharpTheme.axaml` in `Application.Styles`. Set the colors for each theme in `App.Initialize` after `AvaloniaXamlLoader.Load(this)`. This example uses `Avalonia.Media`, `Avalonia.Styling` and `StockSharp.Xaml`.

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

`Panel` sets the background of charts, chart toolbars and table rows. `Header` sets the header background and `Border` sets outlines and grid lines. Apply a second palette to `ThemeVariant.Light` for light mode. Charts with an explicitly chosen theme keep that theme.
