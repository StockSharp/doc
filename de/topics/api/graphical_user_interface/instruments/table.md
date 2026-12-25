# Instrumententabelle

Das Komponente `SecurityGrid` in Avalonia zeigt Instrumente und die neuesten Marktdaten auf Level 1 an. In einer Zeile sehen Sie den Code, den Handelsplatz, den Preis des letzten Handels sowie die besten Bids und Asks.

![Instrumententabelle im Auswahldialog mit Preisen und Volumina der besten Geld- und Briefkurse](../../../../images/gui-security-picker.png)

Im Screenshot ist die Tabelle Teil des [SecurityPicker](picker.md). Die Suche und die Liste der Typen oberhalb der Tabelle gehören zum Auswahlpanel. Wenn die Anwendung bereits die erforderlichen Instrumente ausgewählt hat, enthält nur `SecurityGrid`.

## Tabelle füllen

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Quotes" />
</UserControl>
```

Zuerst füllen Sie `Securities` aus, dann öffnen Sie die benötigten Spalten über ihre konstanten Schlüssel. Sie bleiben unabhängig von der Interface-Sprache gleich. Eine Liste von Instrumenten genügt für Referenzfelder. Preise und Volumen werden getrennt empfangen.

```cs
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public partial class QuotesView : UserControl
{
    public QuotesView()
    {
        InitializeComponent();
        foreach (var key in new[] { "LastTradePrice", "BestBidPrice",
            "BestBidVolume", "BestAskPrice", "BestAskVolume", "Volume" })
            Quotes.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Quotes.Securities.Clear();
        Quotes.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Quotes.ProcessLevel1(changes);
}
```

Rufen Sie `LoadInstruments` in der Benutzeroberflächenfunktion auf. In `UpdateQuotes` übergeben Sie die Preismeldungen gruppiert nach Instrument aus der Tabelle. Zum Beispiel aktualisiert `Level1Fields.LastTradePrice` den Preis des letzten Handels, und `Level1Fields.BestBidVolume` das Volumen am besten gebotenen Preis.

## Daten vom Konnektor

Wenn die Anwendung Quotes über [Connector](xref:StockSharp.Algo.Connector) empfängt, kann sie diese der Eigenschaft `Quotes.MarketDataProvider` zuweisen, anstatt manuell `ProcessLevel1` aufzurufen. Die Tabelle enthält die verfügbaren Werte und verfolgt deren Änderungen. Die Anwendung meldet sich an die Marktdaten.

Wenn Code und Handelsplatz ausgefüllt sind, aber Preise fehlen, überprüfen Sie die Abonnementkonfiguration speziell für diesen Handelsplatz, um die entsprechenden Level-1-Felder zu erhalten und die zugehörigen Spalten sichtbar zu machen. Zum Beispiel `Quotes.HideColumn("Volume")` versteckt die Gesamtvolumen, während die Volumina der besten Angebote erhalten bleiben. Die aktuelle Zeile ist über `SelectedSecurity` zugänglich, alle ausgewählten Zeilen über `SelectedSecurities`.
