# Synchronisation

![Designer Synchronisierung 00](../../../../../../images/designer-sync-00.png)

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

![Designer Synchronisierung 01](../../../../../../images/designer-sync-01.png)

## Wie man auf beide Serien wartet

Verbinden Sie fertige fünf-minütige Kerzen mit dem ersten Eingang, ein-minütige Kerzen mit dem zweiten Eingang. Legen Sie das Synchronisierungsintervall auf eine Minute fest und aktivieren Sie die Liste-Lösung. Verwenden Sie die Ausgänge mit den entsprechenden Nummern.

Nach der ersten Minute ist der Preis nur für einen kurzen Zeitraum bekannt. Warten Sie auf die Vollendung der fünf Minuten Kerze. Im Beispiel haben beide ausgegebenen Kerzen eine Öffnungszeit von 10:00. Der Wert für fünf Minuten wird später bekannt als der erste Minute.

**Zeitüberschreitung** begrenzt die Wartezeit für ein unvollständiges Set nach Ablauf des Fensters. Null lässt die Wartezeit unbeschränkt. Die Zeitüberschreitung wird basierend auf der Ankunftszeit der Daten überprüft. Wenn eine Seite fehlt, kann das abgelaufene Fenster bei der nächsten Aktualisierung verworfen werden. Siehe [Beispiel für Preise](../../schema_samples/get_best_price_for_instrument.md).

![Ein- und Fünfminutenkerzen vor der Synchronisierung](../../../../../../images/designer-sync-timeframes.png)
