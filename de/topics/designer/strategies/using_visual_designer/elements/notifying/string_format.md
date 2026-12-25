# String-Formatter

![Felder des Zeichenfolgenformatierers](../../../../../../images/designer-string-format-00.png)

Der Würfel wandelt einen eingehenden Wert beliebigen Typs in eine Textzeichenfolge um. Die Umwandlung erfolgt anhand einer Vorlage mit Platzhaltern in geschweiften Klammern. Jeder Platzhalter verweist auf den gesamten Wert (`{0}`) oder auf eine seiner Eigenschaften (`{Price}`, `{Trade.Price}` usw.). Nach einem Doppelpunkt kann ein Format angegeben werden, um zu steuern, wie Zahlen, Datumswerte oder andere Objekte im Text erscheinen.

### Eingehende Anschlüsse

- **Eingabe** - der zu formatierende Wert. Der Anschluss akzeptiert Daten beliebigen Typs.

### Ausgehende Anschlüsse

- **Text** - das Ergebnis der Anwendung der Vorlage auf den eingehenden Wert.

### Parameter

- **Vorlage** - Vorlage für die Zeichenfolgenformatierung, die auf den eingehenden Wert angewendet wird. Die Standardvorlage ist `{0}`; das bedeutet, dass der Wert ohne zusätzliche Formatierung eingefügt wird. Platzhalter können Eigenschaftsnamen und Formatzeichenfolgen enthalten, zum Beispiel `Price: {0:0.00}` oder `{Price:0.00}`.

### Beispiele

- Die Vorlage `Price: {0:0.00}` mit Eingabe `10.5` erzeugt `Price: 10.50`.
- Die Vorlage `{Price} - {Volume}` mit dem eingehenden Trade-Objekt `{ Price = 100, Volume = 2 }` erzeugt `100 - 2`.
- Die Vorlage `{Trade.Price} - {Trade.Volume}` mit dem eingehenden Objekt `{ Trade = { Price = 100, Volume = 2 } }` erzeugt `100 - 2`.
- Die Vorlage `Time: {Time:HH:mm:ss}` mit einem eingehenden Objekt mit `Time = 2024-05-01T09:15:00` erzeugt `Time: 09:15:00`.

## Preis mit zwei Dezimalstellen und bruchwertigem Volumen

In der Palette wählen Sie **String-Formatter** aus. Geben Sie den Tick als Eingabe an und setzen Sie das Template `{Price:F2} × {Volume}`. Die Preisformatierung begrenzt die Ausgabe auf zwei Dezimalstellen. Wenn `{Volume}` durch `{Volume:0}` ersetzt wird, wird ein bruchwertiger Volumenwert auf dem Bildschirm auf eine ganze Zahl gerundet. Um Daten aus verschiedenen Quellen zu kombinieren, verwenden Sie [Verkettung von Zeichenfolgen](string_concat.md).

## Empfohlene Inhalte

[Zeichenkettenverkettung](string_concat.md)
[Benachrichtigung](notification.md)
