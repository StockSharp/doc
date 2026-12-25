# Trades nach Strategie

![Designer Transaktionsstrategie 00](../../../../../../images/designer-trades-strategy-00.png)

Der Würfel wird verwendet, um alle Trades der Strategie zu erhalten.

## Eingehende Anschlüsse

- **Handelsinstrument** - das Instrument, für das Trades abgerufen werden sollen. Wenn kein Instrument übergeben wird, werden Trades für alle Instrumente der Strategie an den Ausgang übertragen.

## Ausgehende Anschlüsse

- **Ausführungen** – Handelsvorgänge, die auf dem spezifizierten Instrument erfolgen. Sie können mithilfe des Elements **Chartpanel** angezeigt werden.

## Öffnen und Schließen von Handelspositionen

Zeigen Sie den Ablauf auf dem Diagramm und verbinden Sie die Ordernummern mit der **Ausführungen**-Tabelle. Für [Positionsschutz](../positions/protect.md) verwenden Sie den Ausstieg speziell auf der Öffnungsbestellung. Wenn alle Strategieausführungen auf den Schutz gerichtet sind, werden die eigenen Schließtransaktionen zurück an die Eingabe zurückgegeben.
