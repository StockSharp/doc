# Position

![Designer Positionsansicht 00](../../../../../../images/designer-position-00.png)

Das Element wird verwendet, um Informationen über Positionsänderungen für das angegebene Instrument und Portfolio zu erhalten.

### Eingehende Anschlüsse

- **Handelsinstrument** - das Instrument, für das Sie eine Position erhalten möchten.
- **Portfolio** - das Portfolio, für das Sie eine Position erhalten möchten.

### Ausgehende Anschlüsse

- **Position** - der numerische Wert der Position im Instrument oder der aktuelle Betrag verfügbarer Mittel auf dem Konto. Dieser Wert wird erzeugt, wenn sich entweder die Position oder die Mittel ändern, sowie nach dem Start der Strategie.

### Parameter

- **Geld** - wenn das Flag am Eingang gesetzt ist, akzeptiert das Element nur das Portfolio; die Geldposition für das ausgewählte Portfolio wird an den Ausgang des Elements übergeben.

## Eingangssignal mit einem offenen Position

Vergleichen Sie die aktuelle Position mit null. Verknüpfen Sie das Ergebnis und das Einstiegssignal über die [logische Bedingung](../common/logical_condition.md) **UND**. Nach der ersten Kaufausführung wird das zweite Signal unterdrückt. Bis zur Ausführung kann die Position noch null sein. Überwachen Sie in dieser Zeit auch den Status der aktiven Order.

![UND-Bedingung für Signal und leere Position](../../../../../../images/designer-entry-gate.png)

## Empfohlene Inhalte

[Positionsschutz](protect.md)
