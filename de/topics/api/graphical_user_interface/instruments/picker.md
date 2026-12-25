# Instrumentenauswahl

Fügen Sie `SecurityPicker` hinzu, falls der Benutzer ein Instrument nach Code suchen und ein oder mehrere Zeilen auswählen muss. In Avalonia kombiniert dieses Komponenten eine Suchleiste, Filter und [die Tabelle mit Instrumenten](table.md).

![Suche oberhalb der Aktienliste mit letztem Kurs, Geld- und Briefkurs](../../../../images/gui-security-picker.png)

Der Screenshot zeigt **Alle** im Typfilter. Geben Sie `AAPL` ein und prüfen Sie den Handelsplatz in den Ergebnissen. Instrumente auf verschiedenen Handelsplätzen können denselben Symbolnamen teilen. Um nach Handelsplatz zu filtern, aktivieren Sie `ShowBoardFilter` und setzen Sie `BoardFilter`.

## Eine einzelne Zeile auswählen

Im `None`-Modus ist die Mehrfachauswahl deaktiviert. Der Benutzer kann weiterhin ein einzelnes Instrument auswählen. Der Parameter `ShowCommonStatColumns` zeigt ebenfalls die Spalten für den letzten Handel und die besten Angebote an.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.InstrumentPicker">
    <DockPanel>
        <TextBlock x:Name="CurrentCode" DockPanel.Dock="Bottom" />
        <ui:SecurityPicker x:Name="Picker" SelectionMode="None"
                           ShowTypeFilter="True" ShowCommonStatColumns="True" />
    </DockPanel>
</UserControl>
```

Übergeben Sie die Liste mit Ready mit einem einzigen `SetSecurities`-Aufruf. Wenn der Benutzer eine Zeile auswählt, zeigt der `SecuritySelected`-Handler die Kennung unter der Tabelle an. Wenn die Auswahl entfernt wird, leert er das Feld.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentPicker : UserControl, IDisposable
{
    public InstrumentPicker()
    {
        InitializeComponent();
        Picker.SecuritySelected += OnSelected;
    }

    public Security Selected => Picker.SelectedSecurity;

    public void LoadInstruments(IEnumerable<Security> instruments)
        => Picker.SetSecurities(instruments);

    private void OnSelected(Security instrument)
        => CurrentCode.Text = instrument?.Id ?? string.Empty;

    public void Dispose()
    {
        Picker.SecuritySelected -= OnSelected;
        Picker.Dispose();
    }
}
```

Rufen Sie `Dispose` auf, wenn die Ansicht dauerhaft geschlossen wird. Lesen Sie `Picker.SelectedSecurity`, um die aktuelle Auswahl abzurufen. Eine Zuweisung der Eigenschaft im Code kann den Handler für Benutzerauswahlen umgehen.

## Liste durchsuchen und aktualisieren

- `SearchText` legt die Suchabfrage fest und `SecurityTypeFilter` legt die Instrumentart fest. `FilteredSecurities` enthält die Zeilen, die beiden Filter erfüllen.
- Um mehrere Zeilen auszuwählen, muss `SelectionMode="Row"` festgelegt werden und `SelectedSecurities` gelesen werden. Die Auswahl mehrerer Zellen ist im `Cell`-Modus verfügbar.
- `AddSecurity` und `RemoveSecurity` ändern die lokale Liste der Instrumente einzeln. Um bestimmte Instrumente aus den Ergebnissen auszuschließen, verwenden Sie `ExcludeSecurities`.
- Wenn die Anwendung die Referenzdaten verwalten kann, können Sie einen `SecurityProvider` zuweisen. Marktdaten werden von einem separaten `MarketDataProvider` verwaltet. Um Daten anzuzeigen, die bereits von der Anwendung empfangen wurden, verwenden Sie `ProcessLevel1`.
- `ShowCommonOptionColumns` öffnet Optionsfelder, einschließlich Strike und Volatilität. Um auf die verschachtelte Tabelle zuzugreifen, verwenden Sie `UnderlyingGrid`.

Für WPF befindet sich ein Beispiel für die Laden von Instrumenten in das [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) im `Samples/01_Basic/01_ConnectAndDownloadInstruments`.
