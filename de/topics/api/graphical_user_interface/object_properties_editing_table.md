# Tabelle zum Bearbeiten von Objekteigenschaften

`PropertyGridEx` in Avalonia erstellt eine Tabelle basierend auf den Eigenschaften des Objekts, das an `SelectedObject` übergeben wird. Auf der linken Seite stehen die Eigenschaftsnamen, auf der rechten Seite die Werteditoren. Der Typ des Editors hängt von der Eigenschaftsart ab. Zum Beispiel können für einen Handelsplatz Werte aus einer Liste ausgewählt werden, und für einen Preisstep kann eine Zahl eingegeben werden.

![Erweiterte Eigenschaftstabelle für AAPL mit Suche und den Gruppen Allgemein und Derivate](../../../images/gui-property-data-grid.png)

In dem Screenshot ist der erweiterte Modus aktiv. Klicken Sie auf **Grundeinstellungen**, um die häufig verwendeten Felder zu beibehalten. Der Link oberhalb der Tabelle zeigt Ihnen den Modus an, den Sie wechseln können. Erweitern Sie **Externe ID**, um die Instrumentcodes auf verschiedenen Systemen anzuzeigen.

## Instrumenteneigenschaften anzeigen

Fügen Sie eine Tabelle zur Markups des Views hinzu. Im Beispiel sind die Suche und die Beschreibung der ausgewählten Eigenschaft explizit enthalten.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

Übergeben Sie das Instrument aus der Referenzliste der Anwendung. Um die Anordnung wie im Screenshot angezeigt zu sehen, wechseln Sie nach der Zuweisung des Objekts in den **erweiterten Modus**. Bei Wechseln von Objekten wird die Tabelle erneut überprüft, ob das Objekt grundlegende Eigenschaften besitzt.

```cs
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentProperties : UserControl
{
    public InstrumentProperties()
    {
        InitializeComponent();
        Properties.PropertyValueChanged += (_, _) => IsModified = true;
    }

    public bool IsModified { get; private set; }
    public bool CanSave => IsModified && !Properties.HasValidationErrors;

    public void ShowInstrument(Security instrument)
    {
        Properties.SelectedObject = instrument;
        Properties.IsBasicMode = false;
        IsModified = false;
    }
}
```

`IsModified` im Beispiel verfolgt Änderungen. Die Tabelle bearbeitet direkt die übergebene Instanz. Wenn ein Dialog einen **Abbrechen**-Button benötigt, wird der Tabelle eine Arbeitskopie übergeben und die Änderungen werden erst nach Bestätigung an das ursprüngliche Objekt zurückübertragen.

## Felder und Editoren auswählen

- `UseBasicSettings` wählt die Ansicht anhand der Attribute aus. Setzen Sie die Eigenschaft auf `false`, um immer alle Felder anzuzeigen. Das [Beispiel mit zwei Ansichten](editors/basic_adv_properties_panel.md) zeigt, wie Sie Basiseigenschaften kennzeichnen.
- `HiddenProperties` enthält die angegebenen Eigenschaften, `IsReadOnly` verhindert die Bearbeitung. `SearchText` legt die Suchzeichenkette programmatisch fest.
- `SecurityProvider`, `ExchangeInfoProvider` und `PortfolioProvider` definieren Quellen für Instrumente, Referenzdaten für Handelsplätze und Portfolios. Für eine fertige Menge an Portfolios können Sie `Portfolios` verwenden.
- Integrierte Editor funktionieren mit [Instrumenten](xref:StockSharp.BusinessEntities.Security), [Portfolios](xref:StockSharp.BusinessEntities.Portfolio), [Handelsplätzen](xref:StockSharp.BusinessEntities.ExchangeBoard), [Einheiten der Messung](xref:StockSharp.Messages.Unit), Enumerations, Daten und Zeitintervallen. Anpassbare Editor können über `EditorProviders` verbunden werden.
- Zur zusätzlichen Überprüfung stellen Sie einen `ValueValidator` ein. Abonnieren Sie `ValidationChanged`, wenn die Verfügbarkeit des Befehls auf `HasValidationErrors` abhängt.

Ein Beispiel für die Verwendung von [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) in einem WPF-Fenster befindet sich in `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml`.
