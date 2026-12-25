# Strategie erstellen

## Eine Strategie in Shell schreiben

Dieser Abschnitt gilt für Versionen mit integriertem Editor. Wenn das Fenster **Vorlagen** nur SMA, SMA Index und zwei Stairs-Strategien enthält, [fügen Sie eine Klasse im Quellcode hinzu](#shell-strategy-source). In dieser Version legt **Erstellen** eine Vorlagenbeschreibung an.

Öffnen Sie **Emulation**, klicken Sie auf **+** und wählen Sie eine Vorlage für C#, F# oder Python. Öffnen Sie in den Strategieeinstellungen **Code**. Passen Sie die Vorlage an und wählen Sie ein Instrument mit historischen Daten.

![Quellcode der Strategie im Code-Reiter des Simulators](../../images/shell-code-editor.png)

Zum ersten Prüfstep wählen Sie **C#**, legen das Instrument und die Historie fest, öffnen **Code** und drücken **F5**. Wenn anstatt der Beendigung eine Compiler-Meldung erscheint, finden Sie die Zeilennummer und Position in den Klammern. Zum Beispiel, wenn der Compiler ein Semikolon erwartet, prüfen Sie das Ende des vorherigen Ausdrucks. Korrigieren Sie den Text und starten Sie erneut. Um sicherzustellen, dass die Strategie Kerzen erhält, setzen Sie einen Breakpoint im Handler.

### Eine Bedingung für jede Kerze prüfen

1. Suchen Sie in der C#-Vorlage die Methode `OnCandle`. Setzen Sie den Cursor in die Zeile mit `LogInfo` und drücken Sie **F9**. An dieser Stelle haben `close` und `size` bereits einen Wert.
2. Klicken Sie in den Editor und drücken Sie **F5**. Prüfen Sie beim ersten Halt die lokalen Variablen. Klappen Sie `candle` auf, um die Felder zu sehen. Die gelbe Zeile zeigt die nächste Anweisung.

![Lokale Variablen vor dem Protokollieren der Kerze](../../images/shell-debug-locals-00.png)

Markieren Sie `close` und drücken Sie **Ctrl+Alt+Q**. Fügen Sie der Überwachung zwei weitere Ausdrücke hinzu und bestätigen Sie jeden mit **Enter**.

- `close > candle.OpenPrice` zeigt, ob die Kerze über ihrem Eröffnungskurs geschlossen hat.
- `close * size` multipliziert den Schlusskurs mit dem Auftragsvolumen.

Drücken Sie erneut **F5**. Beim nächsten Halt berechnet der Debugger die Ausdrücke neu und hebt Änderungen hervor. Im Beispiel steigt der Schlusskurs von 61.287,40 auf 61.792,20.

![Geänderte Kurswerte bei der nächsten Kerze](../../images/shell-debug-watch-00.png)

Wählen Sie in der Überwachung eine Zeile und drücken Sie **F2**. Ändern Sie beispielsweise `candle` in `candle.ClosePrice` und bestätigen Sie mit **Enter**. Mit **→** und **←** klappen Sie Objektfelder oder Einträge einer Sammlung auf und zu.

Um nur bei steigenden Kerzen anzuhalten, drücken Sie am Haltepunkt **Shift+F9** und geben Sie `close > candle.OpenPrice` ein. Fahren Sie mit **F5** fort. Setzen Sie den Haltepunkt hinter die Zuweisung an `close`, damit die Variable verfügbar ist.

![Haltepunktbedingung und zwei überwachte Ausdrücke](../../images/shell-editor-condition.png)

Im Beispiel BTCUSDT mit fünfzehnminütigen Kerzen für den 1. März 2024 stellen Sie die Bedingung nach dem zweiten Pausenpunkt ein. Die 00:15 UTC-Kerze schloss bei 61 792,20. Die nächsten drei Kerzen schlossen unter ihrem Öffnungswert. Drücken Sie **F5**, um sie zu überspringen und bei der 01:15 UTC-Kerze zu stoppen, die bei 61 580,00 schloss. Wenn der Debugger jedes Mal anhält, überprüfen Sie den Ausdruck und klicken Sie auf **Anwenden**.

**F10** führt einen Aufruf in einem Schritt aus, **F11** springt hinein und **Shift+F11** kehrt zum Aufrufer zurück. **Shift+F5** beendet das Debuggen. Vergleichen Sie anschließend das [Ergebnis der Emulation](user_interface/emulation.md) mit den Ausführungen.

[Das Signal zweier gleitender Durchschnitte im Designer prüfen](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## Eine Strategie in den Quellcode von Shell aufnehmen

Die in [Shell](../shell.md) enthaltenen Strategien liegen in `Shell.Avalonia/Shell.Core/Strategies/`. Eine eigene Strategie wird ebenfalls dort hinzugefügt und durchläuft drei Schritte: die Strategieklasse, einen Eintrag im Katalog und - falls nötig - ein eigenes Panel.

## Strategieklasse

Eine Strategie ist ein gewöhnlicher Nachfahre von `Strategy` aus StockSharp. Shell-spezifisches enthält sie nicht:

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "Meine Strategie";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// Die Gruppe wird aus den Ressourcen genommen, damit der Parameter in dieselbe Gruppe wie die Standardparameter gelangt.
			.SetDisplay("Länge", "Länge des gleitenden Durchschnitts", LocalizedStrings.Parameters)
			.SetOptimize(10, 50, 5);
	}

	public int Length
	{
		get => _length.Value;
		set => _length.Value = value;
	}

	protected override void OnStarted2(DateTime time)
	{
		base.OnStarted2(time);

		// Datenabonnements und Handelslogik
	}
}
```

Der Einstiegspunkt ist `OnStarted2(DateTime)` und nicht `OnStarted`: Zum Zeitpunkt seines Aufrufs hat die Strategie bereits das Instrument, das Portfolio und die Verbindung erhalten, deshalb kann man Daten direkt hier abonnieren.

Ein Parameter, der mit `Param(...)` und einem angegebenen `SetOptimize(...)` deklariert ist, erscheint automatisch auf der Registerkarte [Optimierung](user_interface/optimization.md): Die Liste der zu durchlaufenden Parameter und die Grenzen des Durchlaufs werden von der Strategie selbst gelesen und nicht separat festgelegt.

## Strategiekatalog

Damit die Strategie im Auswahlfenster erscheint, muss sie an zwei Stellen hinzugefügt werden.

Die erste ist die Fabrik in `BuiltInStrategies`, die eine Instanz anhand der Typkennung erzeugt:

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

Fügen Sie eine Beschreibung zur `_all`-Liste der Klasse `BuiltInStrategyTemplates` hinzu. Deklariere dort die Konstante `MyTypeId` und beziehe sie im Factory-Verfahren als `BuiltInStrategyTemplates.MyTypeId` ein.

```cs
new StrategyTemplateDefinition(MyTypeId, "Meine Strategie", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "Länge", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` liefert das Instrument, das Portfolio, das Volumen und die Kerzenreihe. Für jede zusätzliche Parameterangabe wird der Schlüssel, die Bezeichnung, der Typ, der Anfangswert, der Flag für Erforderlichkeit, der Mindestwert und der Maximalwert angegeben.

Für allgemeine Zwecke ist `StrategyTemplateKinds.Generic` geeignet. Einbuiltige Strategien haben die Werte `Sma`, `SmaIndex`, `StairsTrend`, `StairsCountertrend`. Diagramme, die aus dem Designer importiert wurden, haben die Form `Designer`.

Werte, die der Benutzer auf der **Parameter**-Registerkarte einstellt, werden auf die Instanz in `StrategyMaterializer` übertragen: Dort wird auch neues Parameterparsen hinzugefügt.

Die Einstellungen der Strategie werden von der Shell gespeichert und wiederhergestellt: Eigenen Code zum Speichern müssen Sie nicht schreiben.

### Ein Bereichsbruch testen

Im Beispiel vergleicht `RangeBreakoutStrategy` den Schlusskurs der abgeschlossenen Kerze mit den Grenzen der **vorherigen** Kerze. Speichern Sie zuerst die bisherigen Grenzen in lokalen Variablen. Aktualisieren Sie dann die Felder mit dem Hoch und Tief der neuen Kerze. Die erste Kerze liefert nur die Anfangswerte.

Im Katalog der Vorlagen besitzt das Beispiel die Identifikator `RangeBreakout` und den Namen **Range Breakout**. In `StrategyMaterializer.ApplyBuiltInParameters` wird dem Eigenschaftswert `Series` der Wert `GetSeries(draft)` zugewiesen. Andernfalls kann eine Änderung einer anderen Serie in der Oberfläche die Abonnementverbindung des Strategies nicht beeinflussen.

![Range Breakout in den Strategievorlagen](../../images/shell-breakout-00.png)

Wählen Sie nach dem Kompilieren die neue Zeile unter **Emulation** aus. Der Test mit Viertelstundenkerzen für `BTCUSDT@BNBFT` im März 2024 ergab 564 Trades. Vergleichen Sie zur Kontrolle Zeitpunkt, Kurs und Menge des ersten Kaufs und des folgenden Verkaufs.

## Eigenes Panel

Wenn das Standardpanel mit den Parametern ausreicht, muss nichts getan werden — Shell zeigt es von selbst an. Ein eigenes Panel ist nötig, wenn die Strategie über die Parameter hinaus etwas zu zeigen hat: Wie man es einrichtet und wie man es beobachtet, ist im Abschnitt [Strategiepanel erstellen](create_strategy_panel.md) beschrieben.

## Siehe auch

[Strategiepanel erstellen](create_strategy_panel.md)

[Strategien aus dem Designer ausführen](run_strategies_from_designer.md)
