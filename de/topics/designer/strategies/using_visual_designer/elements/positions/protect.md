# Positionsschutz

![Designer Positionen schützen 00](../../../../../../images/designer-protect-positions-00.png)

![Designer Positionen schützen 01](../../../../../../images/designer-protect-positions-01.png)

Dieser Block wird verwendet, um offene Trades automatisch mit Stop-Loss und Take-Profit zu schützen.

### Eingehende Anschlüsse

- **Eigene Ausführung** - der Trade, der mit Stop-Loss und Take-Profit geschützt werden soll.
- **Preis** - der aktuelle Preis (kann aus einer Kerze, dem letzten Tick usw. entnommen werden). Er ist erforderlich, um den aktuellen Preis des Instruments zu verfolgen und Schutzorders zu aktivieren.

### Ausgehende Anschlüsse

- **Gewinnmitnahme** - eine Order zur Gewinnsicherung.
- **Verlustbegrenzung** - eine Order zur Verlustbegrenzung.
- **Eigene Transaktion** - eine Transaktion, die durch eine der oben genannten Orders erstellt wurde.

### Parameter

Take- und Stop-Parameter

- **Wert** - der Wert des Take oder Stop.
- **Nachlaufend** - gibt an, ob Trailing-Schutz verwendet wird.
- **Zeitüberschreitung** - der Timeout-Wert, nach dem der Schutz zwangsweise zum Marktpreis ausgelöst wird.
- **Market-Orders** - Market-Orders (ohne Preis) zum schnellen Schließen der Position verwenden.

![Designer Positionen schützen 02](../../../../../../images/designer-protect-positions-02.png)

> [!WARNING]
> Eingehende Transaktionen DÜRFEN KEINE Transaktionen der gesamten Strategie sein (der Block [Trades nach Strategie](../common/trades_by_strategy.md)), da dies zu einer fehlerhaften Berechnung der aktuellen Position führt: Die Schutztransaktionen würden ebenfalls zu Strategietransaktionen. Der Block **Positionsschutz** sollte Transaktionen aus dem Ausgabeanschluss **Transaktion** der Würfel [Orderregistrierung](../orders/register.md) und [Position ändern](modify.md) oder ähnlicher Komponenten erhalten, die die Position direkt ändern.

## Prüfen Sie beide Ergebnisse

Senden Sie einen **Trade** aus der [Registrierung eines Einzelorders](../orders/register.md) an den Eingang **Trade**. Führen Sie Preisanpassungen aus einer ausgewählten Quelle an den Eingang **Preis**. Für eine Long-Position mit einem Offset von 0,50 subtrahieren Sie diesen vom Kaufpreis, um das Stop-Loss-Niveau zu ermitteln.

Nutzen Sie zwei separate Perioden, um den Gewinnziel und den Stop individuell zu aktivieren. Finden Sie zuerst die schützende Order und dann ihre Ausführung. Wenn der Block nur Kerzenabschlüsse empfängt, kann er keinen Preisdetektion bei Berührung der Ebene innerhalb der Kerze erkennen.

![Stop-Loss und Take-Profit für einen Einstieg](../../../../../../images/designer-position-guard.png)
