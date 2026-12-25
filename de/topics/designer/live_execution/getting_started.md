# Eine Strategie für das Live-Handeln hinzufügen

Um eine Strategie zum **Live-Handel** hinzuzufügen, klicken Sie im Panel [Schemata](../user_interface/schemas.md) mit der rechten Maustaste auf die gewünschte Strategie aus dem Ordner **Backtest** und wählen ![Designer Live-Handel 00](../../../images/designer-live-trade-00.png) **Live-Handel**. Die Strategie wird dem Ordner **Live-Handel** im Panel **Schemata** hinzugefügt.

![Designer Live-Handel 01](../../../images/designer-live-trade-01.png)

Sie können eine Strategie auch zum Live-Handel hinzufügen, indem Sie im Tab **Rücktest** auf die Schaltfläche ![Designer Live-Handel 00](../../../images/designer-live-trade-00.png) **Live-Handel** klicken.

![Designer Live-Handel 02](../../../images/designer-live-trade-02.png)

Der Ordner **Handel** enthält die Strategien, die für die Ausführung im Live-Handel hinzugefügt wurden. Laufende Strategien sind mit dem Zeichen ![Designer Schaltungs-Panel 02](../../../images/designer-panel-circuits-02.png) markiert, gestoppte Strategien mit dem Zeichen ![Designer Schaltungs-Panel 03](../../../images/designer-panel-circuits-03.png).

## Wie eine Kopie vor dem Start zu überprüfen

Öffnen Sie eine Handelskopie aus dem entsprechenden Ordner. Stellen Sie sicher, dass die ursprüngliche Strategie weiterhin in **Rücktest** bleibt. Für Probefunktionen verwenden Sie `Sample candles` und [Demonstrationsverbindung](../connections_settings.md). Das Diagramm verfügt über eine Quelle aus Kerzen und einen Ausgang an das Diagramm, enthält jedoch keine Handelsorders.

Wählen Sie in der Kopie ein Instrument und ein Demoportfolio aus demselben Marktsegment. Prüfen Sie in den Eigenschaften, ob noch abweichende Instrumente aus dem Test eingetragen sind. Durch das Verschieben in die Gruppe **Live** wird die Instanz noch nicht gestartet.

![Handelskopie über das Kontextmenü der Teststrategie anlegen](../../../images/designer-trading-copy.png)

## Empfohlene Inhalte

[Benutzeroberfläche](user_interface.md)
