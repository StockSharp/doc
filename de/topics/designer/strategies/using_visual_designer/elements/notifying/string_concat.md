# Zeichenkettenverkettung

![Zeichenkettenverkettung Bildschirmfoto](../../../../../../images/designer-string-concat-00.png)

Der Block verbindet mehrere Eingangswerte anhand einer Vorlage mit Platzhaltern in geschweiften Klammern zu einer Zeichenfolge. Pro eindeutigem Namen vor dem ersten Punkt entsteht ein Eingangsanschluss. Über Punkte greifen Sie auf verschachtelte Eigenschaften zu. Nach einem Doppelpunkt können Sie das Format angeben.

### Eingehende Anschlüsse

- Werden dynamisch aus den Platzhalternamen erstellt. Jeder Anschluss akzeptiert Daten beliebigen Typs.

### Ausgehende Anschlüsse

- **Text** - die verkettete und formatierte Zeichenfolge.

### Parameter

- **Vorlage** - Vorlage für die Zeichenfolgenverkettung und -formatierung. Beim Bearbeiten der Vorlage wird die Liste der Eingabeanschlüsse aktualisiert.

### Beispiele

- Die Vorlage `Price: {price:0.00}, Qty: {qty}` mit `price = 10.5` und `qty = 2` erzeugt `Price: 10.50, Qty: 2`.
- Die Vorlage `{time:HH:mm:ss} - {trade.Price}` mit den Anschlüssen `time` und `trade` (`trade.Price = 100`) erzeugt `09:15:00 - 100`.
- Die Vorlage `{side} {volume} @ {trade.Price}` mit den Anschlüssen `side = Buy`, `volume = 1`, `trade.Price = 100` erzeugt `Buy 1 @ 100`.

## Zwei Eigenschaften eines Eingangs

Beginnen Sie mit `{t.Price} × {t.Volume}`. Beide Verweise beginnen mit `t`. Der Block hat daher nur einen Eingang. Schließen Sie dort den Tick an. Ergänzen Sie die Vorlage um `{s}`, damit ein zweiter Eingang für eine vorbereitete Zeichenfolge entsteht. Verwenden Sie kurze Namen aus lateinischen Buchstaben.

Wenn alle Felder aus einem Objekt stammen, reicht ein [String-Formatter](string_format.md). Bei der Ausgabe vergleichen Sie die Zahl mit dem ursprünglichen Tick, insbesondere wenn das Volumen bruchwertig ist.

![Einstellungen für die Textverkettung und Nachrichtenvorlage](../../../../../../images/designer-message-template.png)

## Empfohlene Inhalte

[Zeichenkettenformatierung](string_format.md)
[Benachrichtigung](notification.md)
