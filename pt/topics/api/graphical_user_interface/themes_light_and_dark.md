# Temas dos componentes gráficos S#

Todos os componentes gráficos S# estão desenhados em dois temas \- o claro e o escuro. O tema define-se uma única vez, ao nível da aplicação, e todos os componentes o assumem de imediato: as cores vêm dos recursos e não estão escritas em cada componente.

Tema claro:

![temas da API GUI 01](../../../images/api-gui-light-theme.png)

Tema escuro:

![temas da API GUI 02](../../../images/api-gui-dark-theme.png)

Para definir o tema basta uma linha:

```cs
...
ThemeExtensions.ApplyDefaultTheme();
...
```

**Métodos principais de [ThemeExtensions](xref:StockSharp.Xaml.ThemeExtensions)**

- [ThemeExtensions.ApplyDefaultTheme](xref:StockSharp.Xaml.ThemeExtensions.ApplyDefaultTheme(System.Boolean)) \- aplica o tema escuro ou o claro.
- [ThemeExtensions.Invert](xref:StockSharp.Xaml.ThemeExtensions.Invert) \- muda o tema para o oposto.
- [ThemeExtensions.IsCurrDark](xref:StockSharp.Xaml.ThemeExtensions.IsCurrDark) \- se o tema atual é escuro ou não.

A mudança de tema tem efeito imediato: não é preciso reiniciar a aplicação, todos os painéis e gráficos abertos são redesenhados nas novas cores.

As cores próprias dos componentes de negociação \- subida e descida, compra e venda, níveis do livro de ofertas, grelha das tabelas \- vivem num conjunto de recursos separado e mudam juntamente com o tema. Por isso um componente próprio que retire as cores desse conjunto, em vez de as definir por si, ficará igualmente bem nos dois temas.

## Paleta personalizada no Avalonia

Inclua `StockSharpTheme.axaml` em `Application.Styles`. Em `App.Initialize`, defina as cores de cada tema após `AvaloniaXamlLoader.Load(this)`. O exemplo usa `Avalonia.Media`, `Avalonia.Styling` e `StockSharp.Xaml`.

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

`Panel` define o fundo dos gráficos, das barras de ferramentas dos gráficos e das linhas das tabelas. `Header` define o fundo dos cabeçalhos e `Border` define a cor das bordas e das linhas da grade. Para o modo claro, aplique uma segunda paleta a `ThemeVariant.Light`. Cada gráfico mantém o tema atribuído a ele explicitamente.
