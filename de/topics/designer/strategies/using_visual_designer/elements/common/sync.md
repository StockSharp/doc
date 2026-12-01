## Synchronisierung

![Designer Synchronisierung 00](../../../../../../images/designer_sync_00.png)

Der Block Synchronisierung dient dazu, Daten aus verschiedenen Quellen (zum Beispiel Kerzen verschiedener Instrumente, unterschiedliche Zeitrahmen, Kombinationen aus Kerzen und Transaktionen) zu sammeln und zu synchronisieren und sie anschließend auszugeben, wenn eine bestimmte Menge angesammelt wurde. Dieser Block ist nützlich zum Erstellen eigener Indizes oder für Arbitrage.

## Eingabeanschlüsse

- **Eingang**: Wenn eine neue Datenquelle verbunden wird, werden automatisch ein entsprechender ausgehender Anschluss und ein neuer eingehender Anschluss erstellt. Die Anzahl eingehender Werte ist unbegrenzt.

## Parameter

- **Intervall** bestimmt, zu welchem Zeitfenster ein Wert gehört. Für eine vollständige Gruppe muss aus jedem verbundenen Eingang ein Wert für dasselbe Zeitfenster vorliegen.
- **Elemente löschen** leert die gespeicherten Eingabewerte nach der Ausgabe einer vollständigen Gruppe. Bei deaktivierter Option können die letzten Werte innerhalb desselben Zeitfensters erneut verwendet werden.

## Verwendungsbeispiele

1. Erstellen eines eigenen Index für mehrere Aktien, bei dem unterschiedliche Zeitreihen aus verschiedenen Datenquellen berücksichtigt werden müssen.
2. Arbitrage zwischen verschiedenen Märkten mithilfe synchronisierter Zeitdaten, um zeitliche Preisunterschiede zu erkennen.

Im Beispiel synchronisiert der Block die Fünf-Minuten-Kerzen von `ETHUSDT@BNBFT` und `BTCUSDT@BNBFT`. Die Konverter lesen anschließend die Schlusskurse aus. Die Formel `a / b` übergibt das Verhältnis ETH zu BTC an das Chart. Fehlt in einem Zeitfenster eine Kerze, entsteht dafür kein Punkt.

![Designer Synchronisierung 01](../../../../../../images/designer_sync_01.png)
