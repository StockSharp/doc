# Würfel und Indikator erstellen

Der Algorithmus zum Erstellen eines Würfels oder Indikators aus einer DLL-Assembly ähnelt dem Prozess aus Code (siehe Erstellen eines [Würfels](../using_code/csharp/creating_your_own_cube.md) und eines [Indikators](../using_code/csharp/create_own_indicator.md)), mit Ausnahme der Phase zur Auswahl des Inhalts. Ähnlich wie beim Hinzufügen einer [Strategie aus DLL](../using_dll.md) können Sie sowohl den Würfeltyp als auch den Indikatortyp auswählen, wenn diese in der verbundenen DLL erstellt wurden:

![Würfel und Indikator erstellen 00 (1)](../../../../images/designer-import-element-00.png)

Für das Beispiel eines Indikators wird die Assembly `StockSharp.Algo.Indicators.dll` hinzugefügt. Die Basisklasse für Indikatoren ist [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator).

![Würfel und Indikator erstellen 00 (2)](../../../../images/designer-import-indicator-00.png)

Beim Erstellen eines Würfels binden Sie das NuGet-Paket [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) ein, um den Code zu kompilieren. Es enthält die Basisklasse für alle Würfel: [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement).

Beim Hinzufügen verbundener Würfel oder Indikatoren zum Diagramm müssen Sie die Schritte befolgen, die in den Abschnitten zum [Würfel](../using_code/csharp/creating_your_own_cube.md) oder [Indikator](../using_code/csharp/create_own_indicator.md) beschrieben sind.

## Ein Assembly mit zwei Typen

Die Beispielbibliothek `ChartTools.dll` enthält das benutzerdefinierte Element `CandleSplit` sowie den Indikator `CloseSpan`. Bei der Hinzufügung eines **Benutzerelements** wird der erste Typ ausgewählt. Bei der Hinzufügung eines **Indikator** wird die gleiche DLL ausgewählt und der zweite Typ gewählt. Die Liste zeigt die geeigneten Typen für das hinzuzufügende Element.

In der Palette suchen Sie nach einem Element mit dem Namen einer gespeicherten Konfiguration, beispielsweise `ChartTools`. Im **Indikator**-Block finden Sie die `CloseSpan`-Eigenschaft unter **Typ**. Wenden Sie denselben Kerzenbezug auf beide Szenarien an. Im Tutorial beträgt der Körper der dritten Kerze 0,02. Wenn die Schwellenwert 0,2 beträgt, aktiviert sich der Zweig für kleine Werte. Wenn der Schwellenwert 0,02 beträgt, aktiviert sich der Zweig für große Werte. Der Wertebereich der drei Schlusskurse beträgt in beiden Fällen 0,10.

![Schwelle eines eigenen Bibliotheksblocks in den Diagrammeinstellungen](../../../../images/designer-library-block.png)

## Siehe auch

[Debugging eines DLL-Würfels mit Visual Studio](debug_dll_in_visual_studio.md)
