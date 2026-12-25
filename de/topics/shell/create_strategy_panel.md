# Strategiepanel erstellen

Jede Strategie in [Shell](../shell.md) hat zwei Panels: das Einrichtungspanel im Bereich [Emulation](user_interface/emulation.md) und das Beobachtungspanel im Bereich [Echtzeit](user_interface/real_time.md). Standardmäßig sind beide allgemein: die Parametertabelle und, für die Emulation, eine Registerkarte mit den Einstellungen der Historie. Ein eigenes Panel ist nötig, wenn die Strategie darüber hinaus etwas zu zeigen hat.

## Vorlage

Die Panels liegen in `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`. Ein eigenes Panel ist ein gewöhnliches `UserControl` von Avalonia, in dem eines der beiden allgemeinen Panels verwendet wird:

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="Meine Strategie, Test" />
</UserControl>
```

`TestingView` ist das Einrichtungspanel, `MonitoringView` das Beobachtungspanel. Die Eigenschaft `Header` ist die Beschriftung, mit der sich das Panel in seiner Titelzeile nennt.

Der Datenkontext des Panels ist immer `StrategyDraftViewModel` — genau das Modell, das der Benutzer bearbeitet. Darüber sind der Name der Strategie, ihre Parameter, die Einstellungen des Durchlaufs und der aktuelle Zustand zugänglich, deshalb werden eigene Elemente direkt daran gebunden, ohne auf das Hauptfenster zuzugreifen.

## Panel an die Strategie binden

Welches Panel für welche Strategie angezeigt wird, entscheidet `StrategyDraftViewLocator`. Dort sind die Paare „Bereich + Art der Vorlage - Panel“ aufgeführt:

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// Hier die weiteren Vorlagentypen behandeln.
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

Die letzten beiden Zeilen sind die Standardpanels: Eine Strategie, für die nichts hinzugefügt wurde, erhält sie.

## Ein Counter automatisch aktualisieren

Für die [Breakout-Strategie](create_strategy.md) fügen Sie eine separate Option vor dem allgemeinen `Backtest` hinzu. Überprüfen Sie zwei Modell-Eigenschaften, um sicherzustellen, dass das Panel ausschließlich für diese Vorlage im Emulationsszenario verwendet wird.

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

In der ersten Zeile des Grids werden Textblöcke an `Name` und `Performance.Trades` angehängt. In der zweiten Zeile wird `TestingView` platziert. Nach Beenden wird die Anzahl mit der Spalte **Anzahl der Trades** verglichen. Aktualisierungen während der Berechnung können zu unterschiedlichen Zeiten eintreffen. Klicken Sie das Zahnradsymbol neben dem regulären SMA. Es gibt keine zusätzliche Zeile oberhalb der Parameter. Zurück zum Strategie-Element und klicken Sie dessen Zahnradsymbol. Der Zähler zeigt erneut das Ergebnis dieser Instanz an.

![Getrennte Ergebnisse für Range Breakout und SMA](../../images/shell-breakout-repeat.png)

Um dies über [DesktopDriver](../mcp/desktop_driver.md) zu überprüfen, weisen Sie dem Textblock die Eigenschaft `AutomationProperties.AutomationId="LessonTrades"` zu. Finden Sie ihn mithilfe von `ui_find`. Lesen Sie im Antworttext von `ui_snapshot` den Wert von `state.text.value`. Vergleichen Sie diese Zahl mit `TradesCount` in der erforderlichen Zeile von `ui_grid_rows` nach Beendigung. Für eine neu erstellte Instanz vor dem Start ist der Wert null.

## Kerzen und einen Moving Average anzeigen

Eine Strategieklasse kann die Schnittstelle `IShellStrategyChartSource` implementieren. Die Methode `PrepareChart` erhält das Diagramm von Shell. Fügen Sie eine Kerze einem Kerzenbereich über `AddCandles()` hinzu und einen Durchschnitt über `AddIndicator(average)` hinzu.

Stellen Sie im Handler für die Kerzen die Daten zusammen und senden Sie sie mit einem einzigen Aufruf an das Diagramm. Verwenden Sie für die Kerze und den Indikatorpunkt denselben Zeitstempel.

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

Beim Start wird der Zustand des Indikators zurückgesetzt. In `ReleaseChart` werden Verweise auf Elemente und das Diagramm freigegeben. Im Beispiel wird der gleitende Durchschnitt ausschließlich zur Anzeige verwendet. Im Beispiel wird der erste Wert von SMA(20) für die März-Geschichte von BTCUSDT mit einem Intervall von 15 Minuten auf 61 310,105 berechnet. Fügen Sie die ersten 20 Schlusskurse hinzu und teilen Sie sie durch 20. Der Punkt entspricht dem Kerzenzeitpunkt um 04:45 UTC am 1. März. Sein Wert ist nach Abschluss der Kerze bekannt.

Starten Sie die **gleiche Instanz**. In der Legende sollten sich eine Kerze-Reihe und eine Linie erhalten. Beide Berechnungen erzeugten 2 879 Kerzen, 2 860 durchschnittliche Werte und 564 Ausführungen. Die Prüfung der Handelsausführung bestätigte, dass Zeit, Richtung, Preis und Volumen jeder Operation übereinstimmten.

![Kerzen und orangefarbene SMA 20 im selben Bereich](../../images/shell-custom-chart-00.png)

## Was nicht angezeigt werden muss

Das Trade-Chart, die Statistik, die Equity-Kurve, die Orders und die eigenen Trades müssen in Ihrem Panel nicht gezeichnet werden — das sind eigene Panels daneben, und sie werden für jede Strategie von selbst gefüllt.

## Empfohlene Inhalte

[Strategie erstellen](create_strategy.md)
