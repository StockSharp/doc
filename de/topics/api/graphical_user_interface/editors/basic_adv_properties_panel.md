# Basis- und erweiterte Eigenschaften

In Avalonia ermöglicht `BasicAdvPropertiesPanel` es, mit einer kompakten Form zu beginnen und alle Eigenschaften des gleichen Objekts bei Bedarf zu öffnen. Der Wechsel zwischen Ansichten behält die Bearbeitungen des Objekts bei.

Der Screenshot zeigt AAPL im Grundmodus. Das Formular enthält das Symbol, den Handelsplatz, die Tickgröße und den Volumenschritt. Einige Felder sind leer. Sie wählen unabhängig davon, welche Felder erforderlich sind, welche Felder im Grundmodus angezeigt werden.

![Basisansicht für AAPL mit Preisschritt 0,01 und Volumenschritt 1](../../../../images/gui-basic-advanced-properties-basic.png)

Aktivieren Sie **Erweiterte Einstellungen**. Nun können Sie den Firmenname und die Währung finden sowie die Gruppe **Externe ID** erweitern. Um zum kompakten Ansicht zurückzukehren, deaktivieren Sie den Schalter.

![Erweiterte Ansicht mit Suche sowie Kennungen von Bloomberg, ISIN und weiteren Systemen](../../../../images/gui-basic-advanced-properties-advanced.png)

## Felder für die Basisansicht auswählen

Markt häufig verwendete Eigenschaften mit dem `[BasicSetting]`-Attribut aus `Ecng.ComponentModel`. Das Panel erkennt auch das `[BasicProperty]`-Attribut aus `StockSharp.Xaml.PropertyGrid`. Das `[Required]`-Attribut bestimmt den Pflichtstatus eines Feldes und führt nicht allein dazu, dass das Feld im kompakten Formular nicht angezeigt wird.

In diesem Beispiel ist die Periode des gleitenden Mittelwerts die Einstellung, die die meisten Benutzer ändern. Sie können in den fortgeschrittenen Modus wechseln, wenn sie eine höhere Genauigkeit einstellen müssen.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.SettingsView">
    <pg:BasicAdvPropertiesPanel x:Name="Settings" ShowSearchBox="True" />
</UserControl>
```

```cs
using System.ComponentModel.DataAnnotations;
using Avalonia.Controls;
using Ecng.ComponentModel;

namespace Guide;

public sealed class AverageSettings
{
    [BasicSetting]
    [Display(Name = "Zeitraum")]
    public int Period { get; set; } = 20;

    [Display(Name = "Nachkommastellen")]
    public int Decimals { get; set; } = 2;
}

public partial class SettingsView : UserControl
{
    public SettingsView()
    {
        InitializeComponent();
        Settings.SelectedObject = new AverageSettings();
    }
}
```

## Zwischen den Ansichten wechseln

- Nach der Festlegung von `SelectedObject` prüfen Sie `IsBasicModeAvailable`. Wenn das Objekt keine sichtbaren grundlegenden Eigenschaften besitzt, öffnet sich das Panel eine erweiterte Form.
- Setzen Sie `IsAdvancedMode = true`, um alle Eigenschaften anzuzeigen, oder `IsBasicMode = true`, um zur kompakten Form zurückzukehren, wenn verfügbar.
- `PlainMaxDepth` legt die Tiefe der Ausdehnung für verschachtelte Basis-Eigenschaften fest. Wenn der Wert `0` ist, wird das Panel diese nicht in separate Zeilen aufgeteilt.
- `PostImmediately` steuert die Übertragung des eingegebenen Werts an das Objekt. Ereignisse `PropertyValueChanged` und `CellValueChanged` melden einen gleichnamigen Änderungszustand eines Eigenschaftswertes. Abonnieren Sie eines dieser Ereignisse, um die Einstellungen als geändert zu kennzeichnen. Verwenden Sie einen separaten Befehl der Anwendung zum Speichern in eine Datei.

Wenn benutzerdefinierte Editor, Instrumentquellen oder Portfolios benötigt werden, oder Wertvalidierung erforderlich ist, siehe [Tabelle der Eigenschaften](../object_properties_editing_table.md) und [Werteditor](../editors.md).
