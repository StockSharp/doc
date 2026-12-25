# C# verwenden

Das Erstellen von Strategien aus Code richtet sich an Benutzer, die bevorzugt mit C#-Code arbeiten. Solche Strategien sind im Gegensatz zu Diagrammen nicht in ihren Möglichkeiten eingeschränkt, und jeder Algorithmus kann beschrieben werden.

Der Prozess zum Erstellen einer Strategie findet direkt im [Designer](../../../designer.md) oder in einer **C#**-Entwicklungsumgebung statt (die beliebtesten sind **Visual Studio** und **JetBrains Rider**). Dabei wird eine Bibliothek für die professionelle Entwicklung von Handelsrobotern in **C#** und [API](../../../api.md) verwendet.

Sie können eine neue Strategie hinzufügen, indem Sie im Tab **Allgemein** auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01-button.png) klicken und **Strategie** auswählen. Alternativ klicken Sie mit der rechten Maustaste auf den Ordner **Backtest** im Panel **Schema** und anschließend im Dropdown-Menü auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01-button.png):

![Designer Erstellung einer Strategie 00](../../../../images/designer-creation-of-strategy-00.png)

Nach dem Klicken auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01-button.png) erscheint ein Fenster, in dem der Inhaltstyp ausgewählt wird, auf dessen Grundlage die Strategie erstellt werden soll:

![Designer Erstellung eines Quellcode-Elements 00](../../../../images/designer-creation-of-element-containing-source-code-00.png)

Um eine Strategie aus C#-Code zu erstellen, müssen Sie den zweiten Tab auswählen. Sie können außerdem eine Vorlage auswählen, die als Anfangscode verwendet wird.

Nach dem Klicken auf **OK** erscheint eine neue Strategie im Ordner **Backtest** des Panels **Schema**, ähnlich wie beim Erstellen einer Strategie aus [Diagrammen](../using_visual_designer.md). Auch die Aktionen zum Löschen oder Umbenennen der Strategie sind ähnlich.

Anstelle eines Diagramms wird jedoch ein C#-Code-Editor angezeigt:

![Designer Erstellung eines Quellcode-Elements 01](../../../../images/designer-creation-of-element-containing-source-code-01.png)

Die [Anleitung zu Editor und Debugger](editor.md) zeigt, wie Sie eine Strategie mit historischen Daten schrittweise ausführen und ihre Variablen prüfen.

Der Code-Editor-Tab besteht aus den Panels **Quellcode** und **Fehlerliste**. Das Panel **Quellcode** enthält den eigentlichen C#-Code-Editor. Oben befindet sich eine Symbolleiste, in der Hervorhebungen wie **Aktuelle Zeile**, **Zeilennummer** usw. ein- oder ausgeschaltet werden können. Um die Schriftgröße zu erhöhen, können Sie die Kombination CTRL+MouseWheel verwenden.

Das Panel **Fehlerliste** ist eine Tabelle mit einer Liste der Fehler im Code. Ein Doppelklick auf eine Zeile bewegt den Cursor im Panel **Quellcode** automatisch an die Fehlerstelle. Fehler und Warnungen der Kompilierung sind außerdem direkt im Codetext mit einer Wellenlinie unterstrichen.

Nach dem Bearbeiten des Codes erscheint rechts unten in der **Fehlerliste** das Symbol ![Designer Erstellung des Würfels mit Quellcode 03](../../../../images/designer-creation-of-element-containing-source-code-03.png). Es zeigt an, dass der bisherige Build veraltet ist. Designer kompiliert den Code nach einer kurzen Pause. Nach erfolgreicher Kompilierung verschwindet das Symbol.

Das Ausführen der Strategie im [Rücktest](../../backtesting/user_interface.md), im [Live-Betrieb](../../live_execution/getting_started.md) und andere Operationen funktionieren ähnlich wie bei einer Strategie aus Diagrammen.
