# Fenster zur Portfolioauswahl

In Avalonia öffnet sich das `PortfolioPickerWindow` über das Elternfenster und gibt das ausgewählte [Portfolio](xref:StockSharp.BusinessEntities.Portfolio) zurück. Der Benutzer kann die Anfangs-, aktuelle und blockierte Beträge vor der Bestätigung der Auswahl vergleichen.

![Auswahl aus fünf Portfolios anhand von Namen und Geldbeständen](../../../../images/gui-portfolio-picker-window.png)

Geben Sie einen Teil des Namens in das Feld **Suche** ein. Zum Beispiel findet eine Suche nach `Main` im Liste die Einträge `Main Account`. Die Anzahl der Zeilen oberhalb der Tabelle zeigt an, wie viele Einträge der Filter erfüllt. Doppelklicken Sie auf eine Zeile oder wählen Sie diese aus und klicken Sie auf **OK**.

## Ausgewähltes Portfolio in Avalonia abrufen

Geben Sie die verfügbaren Portfolios an `SetPortfolios` weiter. Wenn ein Portfolio bereits in der Anwendung ausgewählt ist, weisen Sie es nach dem Ausfüllen der Liste an `SelectedPortfolio` zu. Das Fenster gibt das Ergebnis über `ShowDialog<Portfolio>` zurück. Falls eine Abbruchaktion erfolgt, ist das Ergebnis `null`, wodurch die vorherige Auswahl im Beispiel beibehalten wird.

```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Xaml;

namespace Guide;

public static class PortfolioSelection
{
    public static async Task<Portfolio> ChooseAsync(
        Window owner, IEnumerable<Portfolio> available, Portfolio current)
    {
        using var dialog = new PortfolioPickerWindow();
        dialog.SetPortfolios(available);
        dialog.SelectedPortfolio = current;

        var selected = await dialog.ShowDialog<Portfolio>(owner);
        return selected ?? current;
    }
}
```

Rufen Sie `await PortfolioSelection.ChooseAsync(this, portfolios, current)` aus der Handler-Methode des übergeordneten Fensters auf. Wenn das Fenster zum ersten Mal ohne ausgewähltes Portfolio geöffnet wird, können Sie `null` übergeben. In diesem Fall bleibt die Auswahl nach Abbruch leer.

Um Portfolios von einem Anbieter zu empfangen, legen Sie `PortfolioProvider` fest. Um die Liste manuell zu verwalten, verwenden Sie `AddPortfolio`, `RemovePortfolio` und `ClearPortfolios`. Legen Sie `PortfolioFilter` fest, um den Anfangssuchtext bereitzustellen.

In WPF zeigt der [Portfolio-Selector](xref:StockSharp.Xaml.PortfolioPickerWindow) die Bestätigung mit `DialogResult`. Lesen Sie `SelectedPortfolio` nach der Bestätigung der Auswahl durch den Benutzer.
