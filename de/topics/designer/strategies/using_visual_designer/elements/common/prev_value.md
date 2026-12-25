# Vorheriger Wert

![Designer Vorheriger Wert 00](../../../../../../images/designer-previous-value-00.png)

Der Würfel wird verwendet, um den vorherigen an den Eingang übergebenen Wert mit dem angegebenen Offset zu erhalten.

## Eingehende Anschlüsse

- **Beliebige Daten** - ein bestimmter Datentyp, der empfangen und weitergegeben wird.

## Ausgehende Anschlüsse

- **Beliebige Daten** - ein bestimmter Datentyp, der empfangen und weitergegeben wird; am Eingang mit dem in den Parametern angegebenen Offset eingegangen.

## Parameter

- **Datentyp** - der Datentyp, der über den Eingabeanschluss eingegeben werden kann. Wenn Sie diesen Parameter ändern, wird der Datentyp für die Parameter automatisch geändert.
- **Versatz** - die Größe des Offsets, also um wie viele Änderungen der Ausgabewert dem Eingabewert hinterherhinkt.

## Um eine Kerze verschieben

Setzen Sie den Typ auf **Kerzen** und eine Verschiebung von 1. Nach der ersten abgeschlossenen Kerze wird nichts zurückgegeben. Bei der zweiten Kerze wird die Ausgangszeit mit der Ausgangszeit der ersten Kerze verglichen. Bei der dritten Kerze wird die Ausgangszeit mit der Ausgangszeit der zweiten Kerze verglichen. Wenn ein Signal nur nach mehreren Ereignissen erforderlich ist, verwenden Sie [Verzögerung](delay_value.md).

![Kerzenreihe an den Blöcken für Vorwert und Signalverzögerung](../../../../../../images/designer-previous-candle.png)

## Empfohlene Inhalte

[Zufallswert](random.md)
