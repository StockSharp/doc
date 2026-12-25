# Optimierungsparameter

Die Optimierung wird für Strategieparameter mit den folgenden Typen durchgeführt:

- Numerisch (ganzzahlig und gebrochen)
- Instrument und Datentyp aus der ausgewählten Liste
- Zeit ([TimeSpan](xref:System.TimeSpan))
- Boolescher Wert (Wahr-Falsch)
- [Unit](../../api/strategies/unit_type.md)-Wert

Standardmäßig erscheinen alle Parameter mit diesen Typen in der [Tabelle der Optimiererparameter](brute_force.md). Um einen Parameter von der Optimierung auszuschließen:

- Im Fall eines [Diagramms](../strategies/using_visual_designer.md) wählen Sie den erforderlichen Block, öffnen seine Eigenschaften, wechseln zu **Erweiterte Einstellungen** und deaktivieren das Flag **Parameter**:

![Designer Optimierung 01](../../../images/designer-optimization-01.png)

- Bei [Code](../strategies/using_code.md) müssen Sie beim Definieren eines Parameters Code schreiben und die Eigenschaft [CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize) ändern:

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// Parameter für die Optimierung deaktivieren
_long.CanOptimize = false;
```

Öffnen Sie nach dem Ändern der verfügbaren Optimierungsparameter das [Optimierungs-Panel](brute_force.md) erneut.

## Definieren Sie die Werte zum Testen

Aktivieren Sie nur die notwendigen Linien. Für den Zeitraum legen Sie **Von**, **Bis** und **Schritt** fest. Für das Instrument oder den Datentyp wählen Sie Werte aus der Liste. Wenn numerische Grenzen identisch sind, bleibt der Parameter fest und muss in jeder Ausführung enthalten sein.

Für den Bereich von 20 bis 30 mit einem Schritt von 4 ergeben sich die Werte 20, 24 und 28. Der Wert 30 wird automatisch nicht berücksichtigt. Korrigieren Sie die Zeile vor der Ausführung, wenn der Schritt null ist. Überprüfen Sie die Anzahl der Optionen in jeder Zeile gegenüber [der Gesamtanzahl der Rücktests](brute_force.md).

![Periodenbereiche und Schrittweite beider gleitender Durchschnitte](../../../images/designer-parameter-range.png)
