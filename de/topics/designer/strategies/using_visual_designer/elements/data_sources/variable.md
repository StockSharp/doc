# Variable

![Variable Bildschirmfoto](../../../../../../images/designer-variable-00.png)

Der Würfel wird verwendet, um Werte zu speichern und den zuvor gespeicherten Wert in der Elementkette weiterzugeben.

### Eingehende Anschlüsse

- **Beliebige Daten** – der Wert des ausgewählten Typs, der statt des Standardwerts gespeichert wird.
- **Auslöser** – das Signal (jeder Wert außer `False`), das den Zeitpunkt bestimmt, zu dem der gespeicherte Wert über den Ausgangsanschluss weitergegeben werden muss.

### Ausgehende Anschlüsse

- **Beliebige Daten** – der Wert des ausgewählten Typs der übergebenen Daten.

### Parameter

- **Datentyp** - der Typ der in der Variablen gespeicherten Daten; der Typ der Eingabe- und Ausgabeparameter hängt vom ausgewählten Datentyp ab.
- **Wert** - der Standardwert, der in der Variablen gespeichert ist. Dieser Wert wird verwendet, wenn am Eingang des Elements keine anderen Werte empfangen wurden.
- **Beim Start auslösen** - wenn das Kontrollkästchen ausgewählt ist, wird der Wert beim Start der Strategie weitergegeben.

Wenn der Datentyp **Handelsinstrument** oder **Portfolio** ausgewählt ist, kann der Standardwert fehlen. In diesem Fall werden diese Daten bei gesetztem Flag **Parameter** in den Eigenschaften während der Strategieausführung aus den entsprechenden Eigenschaften der Strategie entnommen.

## Ein Volumen für mehrere Orders

Verbinden Sie eine numerische Variable mit den Volumeneingängen beider Handelsseiten. Legen Sie den Anfangswert auf 1 fest und geben Sie den Parameter an die Strategieeigenschaften aus. In einem separaten Rücktest wird das Volumen der Instanz auf 3 geändert. Vergleichen Sie die Handelsvorgänge und die endgültige Position. Im Beispieltest änderte sich die Position von +1 auf +3, während der Anfangswert im Diagramm weiterhin 1 blieb.

![Volumenvariable in den Strategieeinstellungen](../../../../../../images/designer-volume-parameter.png)

## Empfohlene Inhalte

[Indexer](../converters/indexer.md)
