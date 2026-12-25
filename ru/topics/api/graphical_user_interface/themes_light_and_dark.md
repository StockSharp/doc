# Темы графических компонентов S\#

Все графические компоненты S\# оформлены в двух темах \- светлой и тёмной. Тема задаётся один раз, на уровне приложения, и её подхватывают все компоненты сразу: цвета берутся из ресурсов, а не прописываются в каждом контроле.

Светлая тема:

![темы API GUI 01](../../../images/api-gui-light-theme.png)

Тёмная тема:

![темы API GUI 02](../../../images/api-gui-dark-theme.png)

Для установки темы достаточно одной строчки:

```cs
...
ThemeExtensions.ApplyDefaultTheme();
...
```

**Основные методы [ThemeExtensions](xref:StockSharp.Xaml.ThemeExtensions)**

- [ThemeExtensions.ApplyDefaultTheme](xref:StockSharp.Xaml.ThemeExtensions.ApplyDefaultTheme(System.Boolean)) \- применяет тёмную либо светлую тему.
- [ThemeExtensions.Invert](xref:StockSharp.Xaml.ThemeExtensions.Invert) \- переключает тему на противоположную.
- [ThemeExtensions.IsCurrDark](xref:StockSharp.Xaml.ThemeExtensions.IsCurrDark) \- текущая тема тёмная или нет.

Смена темы действует немедленно: перезапуск приложения не нужен, все открытые панели и графики перерисовываются в новых цветах.

Цвета, специфичные для торговых компонентов \- рост и падение, покупка и продажа, уровни стакана, сетка таблиц \- живут отдельным набором ресурсов и меняются вместе с темой. Поэтому собственный контрол, который берёт цвета из этого набора, а не задаёт их сам, будет выглядеть одинаково уместно в обеих темах.

## Своя палитра в Avalonia

Подключите `StockSharpTheme.axaml` в `Application.Styles`. В методе `App.Initialize` после `AvaloniaXamlLoader.Load(this)` задайте цвета для нужной темы. Пример использует пространства имён `Avalonia.Media`, `Avalonia.Styling` и `StockSharp.Xaml`.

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

Цвет `Panel` задаёт фон графика, его панели инструментов и строк таблиц. `Header` задаёт фон заголовков, `Border` — рамки и линии сетки. Для светлой темы примените вторую палитру к `ThemeVariant.Light`. Если вы явно выбрали тему отдельного графика, он её сохранит.
