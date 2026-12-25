# DLL verwenden

## Wie das Assembly installiert und aktualisiert wird

Im **Allgemein → Importieren → Strategie**, wählen Sie **DLL**. Geben Sie die Datei und die spezifische Strategietyp aus der Liste an. Überprüfen Sie den Pfad und die Änderungszeit. Fügen Sie erforderliche Bibliotheken der kompatiblen Versionen hinzu. Laden Sie nur Assemblys mit bekannten Ursprungslage.

Stoppen Sie den Lauf und ersetzen Sie die DLL unter demselben Pfad. Im Beispiel `DepthLab` ändert sich der Name der Quelle beim erneuten Kompilieren von `Book A` in `Book B`. Vergleichen Sie die Ergebnisse für denselben Orderbuchstand vor und nach dem Neustart von Designer. Speichern Sie beim [Export](../export_import/export.md) zusätzlich das Diagramm oder den Quellcode, damit Sie die Strategie später bearbeiten können.

![Pfad, Version und gewählter Typ der Strategiebibliothek](../../../images/designer-dll-metadata.png)

Die Verwendung fertiger DLLs ist für Benutzer vertraut, die kontinuierlich in den Umgebungen **Visual Studio** und **JetBrains Rider** arbeiten möchten. Dieser Ansatz bietet mehrere Vorteile gegenüber dem Schreiben von [Code](using_code.md) innerhalb von **Designer**:

- Erweiterter Code-Editor im Vergleich zum integrierten Editor in **Designer**.
- Beim Neukompilieren des Codes werden Inhalte in **Designer** automatisch aktualisiert.
- Möglichkeit, Code auf mehrere Dateien aufzuteilen (beim Ansatz mit [Code](using_code.md) ist nur die Variante OneFile-OneStrategy möglich).
- Verwendung des [Debuggers](using_dll/debug_dll_in_visual_studio.md).

### Projekt in Visual Studio erstellen

1. Um eine Strategie in **Visual Studio** zu erstellen, müssen Sie ein Projekt anlegen:

![Designer Erstellen eines DLL-Würfels in Visual Studio 00](../../../images/designer-creating-dll-element-in-visual-studio-00.png)

2. Anschließend müssen Sie den Strategiecode schreiben. Für einen schnellen Start können Sie den SmaStrategy-Code kopieren, der als Vorlage in [Strategie aus Code](using_code/csharp/first_strategy.md) erstellt wird:

![Designer Erstellen eines DLL-Würfels in Visual Studio 03](../../../images/designer-creating-dll-element-in-visual-studio-03.png)

3. Um den Code zu kompilieren, binden Sie das NuGet-Paket [StockSharp.Algo](https://www.nuget.org/packages/stocksharp.algo) ein, das die Basisklasse für alle Strategien enthält: [Strategy](xref:StockSharp.Algo.Strategies.Strategy).

![Designer Erstellen eines DLL-Würfels in Visual Studio 04](../../../images/designer-creating-dll-element-in-visual-studio-04.png)

Wenn die Strategie Charting-Schnittstellen verwendet, binden Sie das NuGet-Paket [StockSharp.Charting.Interfaces](https://www.nuget.org/packages/stockSharp.charting.interfaces) ein. Diese Schnittstellen enthalten keine eigentliche Chartlogik und werden nur benötigt, um den Code zu kompilieren. Wenn die Strategie in **Designer** läuft, erfolgt die reale Chartdarstellung über diese Schnittstellen.

4. Nach dem Erstellen der Strategie muss das Projekt gebaut werden, indem Sie im Tab **Erstellen** auf **Projektmappe erstellen** klicken.

![Designer Erstellen eines DLL-Würfels in Visual Studio 01](../../../images/designer-creating-dll-element-in-visual-studio-01.png)

5. Standardmäßig wird das Projekt in Visual Studio in den Ordner …\\bin\\Debug\\net10.0 gebaut.

![Designer Erstellen eines DLL-Würfels in Visual Studio 02](../../../images/designer-creating-dll-element-in-visual-studio-02.png)

### DLL zu Designer hinzufügen

1. Das Hinzufügen einer Strategie aus einer DLL ähnelt dem Erstellen einer Strategie aus [Code](using_code.md). In der Phase zur Definition des Inhaltstyps müssen Sie jedoch **DLL** auswählen:

![Designer DLL-Strategie erstellen 00](../../../images/designer-creation-strategy-dll-00.png)

2. Im Fenster müssen Sie den Pfad zur Assembly angeben (sie muss mit .NET 10 kompatibel sein) und den Typ auswählen. Letzteres ist erforderlich, weil eine DLL mehrere Strategien (oder [Würfel mit Indikatoren](using_dll/create_element_and_indicator.md)) enthalten kann. Nach dem Klicken auf **OK** wird die Strategie zum Panel **Schema** hinzugefügt und ist einsatzbereit:

![Designer DLL-Strategie erstellen 01](../../../images/designer-creation-strategy-dll-01.png)

3. Das Starten der Strategie im [Rücktest](../backtesting/user_interface.md), im [Live-Betrieb](../live_execution/getting_started.md) und andere Operationen funktionieren ähnlich wie bei einer Strategie aus Diagrammen und Code:

![Designer DLL-Strategie erstellen 02](../../../images/designer-creation-strategy-dll-02.png)
